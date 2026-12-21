---
title: "NASBOOST M13-N vs CWWK M8 vs CWWK Q670 Plus vs NASBOOST C246-N: Bo mạch chủ NAS nào tốt nhất cho NAS DIY?"
lang: "vi"
slug: "nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas"
canonical_url: "https://www.nasboost.com/vi/nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas/"
tags: ["bo mạch chủ NAS", "chọn phần cứng", "homelab", "NAS", "NAS tự làm"]
---

## 1. Giới thiệu: chọn bo mạch chủ NAS cho gia đình

Bài so sánh NASBOOST M13-N vs CWWK M8 vs CWWK Q670 Plus vs NASBOOST C246-N này giới hạn trong cùng một kịch bản **NAS gia đình**: 4–8 ổ, chia sẻ tệp và sao lưu, thư viện Plex/Jellyfin, vài container Docker và một hai VM nhẹ, chạy 24/7. Máy chủ rack doanh nghiệp, ảo hóa nặng và AI cục bộ không thuộc phạm vi.

- [**NasBoost M13-N**](https://www.nasboost.com/vi/product/nasboost-m13-n-nas-motherboard-itx/) — Intel N150, 6 SATA có hot-swap, dual 2.5GbE, DDR4 SO-DIMM, Mini-ITX, kèm tản nhiệt. **248,98 US$**.
- [**CWWK M8 (N150)**](https://cwwk.com/products/nas-storage-cwwk-nas-motherboard-m8) — Intel N150, 8 SATA qua 2× SFF-8643, dual 2.5GbE cộng 10GbE onboard, DDR5 SO-DIMM. **340,62 US$**.
- [**CWWK Q670 Plus**](https://www.cwwkipc.com/product/nas-storage/nas-motherboard/nas-b-q670-plus/) — nền tảng LGA1700 Q670, 8 SATA gốc, ba M.2, DDR5 hai kênh, PCIe 5.0 x16. **248,38 US$**.
- [**NASBOOST C246-N**](https://www.nasboost.com/vi/product/nasboost-c246-n-nas-motherboard-itx/) — LGA1151 C246, 8 SATA gốc, ba M.2 PCIe 3.0 x4, DDR4 ECC, 3× 2.5GbE cộng 1GbE vPro, PCIe 3.0 x16 hỗ trợ bifurcation. **158,98 US$**.

**Lưu ý giá:** Giá là giá cơ bản bằng USD tại thời điểm đăng bài; thuế và phí vận chuyển được tính khi thanh toán.

**Trả lời ngắn:** **NasBoost M13-N** phù hợp nhất với phần lớn NAS gia đình 6 ổ tiết kiệm điện. Chọn **CWWK M8 (N150)** cho 8 ổ có 10GbE onboard, **NASBOOST C246-N** cho 8 ổ ECC giá trị và mở rộng, và **CWWK Q670 Plus** cho hiệu năng tối đa.

![Bo mạch chủ NAS NasBoost M13-N N150 6 ổ](https://www.nasboost.com/wp-content/uploads/MI13-N_main1.png)

NasBoost M13-N: bo mạch chủ NAS Mini-ITX Intel N150 với 6× SATA, dual 2.5GbE và DDR4 SO-DIMM.

## 2. So sánh thông số

| Mục              | NasBoost M13-N                                            | CWWK M8 (N150)                                         | CWWK Q670 Plus                                | NASBOOST C246-N                                            |
|------------------|-----------------------------------------------------------|--------------------------------------------------------|-----------------------------------------------|------------------------------------------------------------|
| **Giá bo mạch**  | **248,98 US$**                                            | **340,62 US$**                                         | **248,38 US$**                                | **158,98 US$**                                             |
| **CPU**          | Intel N150 4C/4T tối đa 3,6GHz                            | Intel N150 4C/4T tối đa 3,6GHz                         | LGA1700 Intel thế hệ 12/13/14 Q670            | LGA1151 Xeon E-2100/E-2200, Core thế hệ 8/9, C246          |
| **Điện CPU**     | 6W TDP                                                    | 6W TDP                                                 | Khuyến nghị 65W, tối đa 125W                  | Tùy CPU; khuyến nghị dòng T                                |
| **RAM**          | 1× DDR4 SO-DIMM tối đa 32GB đơn kênh                      | 1× DDR5 SO-DIMM 4800 tối đa 48GB theo manual, đơn kênh | 2× DDR5 U-DIMM hai kênh tối đa 96GB           | 2× DDR4 UDIMM ECC/không ECC hai kênh tối đa 64GB           |
| **SATA**         | 6× SATA 3.0 (1 gốc + 5 qua JMB585), hỗ trợ hot-swap       | 8× SATA 3.0 qua 2× SFF-8643                            | 8× SATA 3.0 gốc                               | 8× SATA 3.0 gốc                                            |
| **M.2 NVMe**     | 2× M.2 NVMe PCIe 3.0 x1                                   | 2× M.2 2280 NVMe PCIe 3.0 x1                           | 3× M.2: 2× PCIe 4.0 x4 + 1× PCIe 3.0 x4       | 3× M.2 2280 NVMe PCIe 3.0 x4                               |
| **Mạng**         | 2× Intel i226-V 2.5GbE                                    | 2× Intel i226-V 2.5GbE + 1× 10GbE                      | 2× Intel i226-V/i226-LM 2.5GbE vPro           | 3× Intel i226-V 2.5GbE + 1× Intel i219-LM 1GbE vPro        |
| **PCIe**         | 1× PCIe 3.0 x4 mở, tín hiệu x2                            | 1× PCIe x1, dùng chung WiFi M.2 E-Key                  | 1× PCIe 5.0 x16                               | 1× PCIe 3.0 x16 hỗ trợ bifurcation                         |
| **Hiển thị**     | HDMI 2.0 + DP 1.2 4K@60Hz                                 | HDMI + DP 4K@60Hz                                      | HDMI 2.0 + DP 1.4 4K@60Hz                     | 2× HDMI                                                    |
| **Quạt**         | 3× 4-pin: 1 CPU + 2 SYS                                   | 1 CPU + 1 SYS                                          | 1 CPU + 1 SYS                                 | 3× 4-pin: 1 CPU + 2 SYS                                    |
| **Nguồn**        | ATX 24+4                                                  | ATX theo manual                                        | ATX 24+8, khuyến nghị 500W+ cho 8 ổ           | ATX 24+4                                                   |
| **Tản nhiệt**    | 115X, kèm sẵn                                             | Xác nhận với người bán                                 | 115X/1700, CPU và tản riêng                   | 115X, CPU và tản riêng                                     |
| **Kích thước**   | Mini-ITX 17×17cm                                          | Mini-ITX 170×170mm theo manual                         | Mini-ITX 17×17cm                              | Mini-ITX 17×17cm                                           |
| **Hệ điều hành** | TrueNAS, Unraid, OMV, Proxmox, ESXi, Linux, fnOS, Windows | TrueNAS, Unraid, OMV, PVE, Windows, Linux; chỉ UEFI    | TrueNAS, Unraid, OMV, Proxmox, Linux, Windows | Windows, Synology, Unraid, TrueNAS, PVE, ESXi, Linux, fnOS |

**Điểm chính:** M13-N là bo mạch NAS Mini-ITX đơn giản nhất cho 4–6 ổ, dùng DDR4 rẻ và có tản nhiệt kèm sẵn. CWWK M8 NAS motherboard là lựa chọn duy nhất có 10GbE onboard nhưng đắt nhất và cần DDR5 cùng cáp breakout. CWWK Q670 NAS motherboard mạnh nhất và mở rộng tốt nhất, còn C246-N có giá bo mạch thấp nhất với 8 SATA gốc, ECC và PCIe bifurcation. Thông số CWWK theo [manual M8 chính thức](https://www.cwwkipc.com/wp-content/uploads/2026/03/CWWK-NAS-B-M8-White-10GbE-8-Bay-NAS-Motherboard-User-BIOS-Manual.pdf) và [manual Q670 Plus](https://www.cwwkipc.com/wp-content/uploads/2026/04/CWWK-NAS-B-Q670-Plus.pdf); kiểm tra đúng phiên bản trước khi mua.

## 3. Hiệu năng CPU và hiệu quả năng lượng

M13-N và M8 dùng [**Intel N150**](https://www.intel.com/content/www/us/en/products/sku/236846/intel-processor-n150-6m-cache-up-to-3-60-ghz/specifications.html) (4 nhân/4 luồng) cho hệ thống chạy liên tục. Q670 Plus là nền tảng desktop LGA1700, mạnh nhất nhóm. C246-N dùng LGA1151 hỗ trợ Xeon E-2100/E-2200 và Core thế hệ 8/9; cho 24/7 nên chọn dòng T như i5-8500T.

- **Chia sẻ tệp:** cả bốn đều đủ; nút thắt là mạng và ổ đĩa.
- **Plex/Jellyfin:** N150 có transcode phần cứng 4K; C246-N có Quick Sync với CPU có iGPU; Q670 Plus cần CPU có iGPU (không phải dòng F).
- **Docker:** M13-N và M8 chạy tốt Pi-hole, Immich, Home Assistant, Nextcloud nếu đủ RAM.
- **Ảo hóa:** M13-N/M8 cho vài VM nhẹ; C246-N là nền tảng Proxmox/ECC; Q670 Plus cho nhiều VM và cơ sở dữ liệu.
- **Tải nặng:** biên dịch, CAD, AI cục bộ, nhiều VM nên dùng Q670 Plus.

**Bo mạch NAS N150 tốt nhất** cho server gia đình tiết kiệm điện nằm ở phân khúc này, nhưng 6W TDP không phải tổng công suất hệ thống; NIC, RAM, ổ đĩa, quạt và nguồn đều ảnh hưởng.

## 4. Mở rộng lưu trữ: 6 SATA vs 8 SATA

- **M13-N:** 6× SATA 3.0 (1 gốc + 5 qua JMB585), **hỗ trợ hot-swap SATA**, kết nối trực tiếp không cần cáp breakout — lý tưởng làm **bo mạch NAS 6 SATA** cho 4–6 ổ.
- **M8:** 8× SATA 3.0 qua 2× SFF-8643; cần hai cáp breakout.
- **Q670 Plus:** 8× SATA 3.0 gốc kết nối trực tiếp.
- **C246-N:** 8× SATA 3.0 gốc với giá bo mạch thấp nhất — lựa chọn **bo mạch NAS 8 SATA** đáng tiền.

<!--THE END-->

- **M13-N:** 2× M.2 NVMe PCIe 3.0 x1 cho ổ hệ thống, mirror hoặc cache nhẹ.
- **M8:** 2× M.2 2280 NVMe PCIe 3.0 x1.
- **Q670 Plus:** 3× M.2 (2× PCIe 4.0 x4 + 1× PCIe 3.0 x4), nhanh nhất.
- **C246-N:** 3× M.2 2280 NVMe PCIe 3.0 x4, nhiều khe và băng thông hơn M13-N/M8 với giá thấp hơn Q670 Plus.

Với RAID, ZFS và Unraid, M13-N không có RAID cứng mà dùng RAID phần mềm; JMB585 hỗ trợ Linux NAS và hot-swap. C246-N có ECC và 8 SATA gốc, rất hợp TrueNAS/ZFS và Unraid 8 ổ. Q670 Plus phù hợp pool NVMe tốc độ cao và ảo hóa; M8 hợp NAS 8 ổ + 10GbE nhưng mở rộng PCIe hạn chế.

**Chọn 4–8 ổ:** 4–6 ổ tiết kiệm điện và chi phí: M13-N. 8 ổ có 10GbE onboard: M8. 8 ổ SATA gốc + ECC: C246-N. 8 ổ NVMe nhanh + hiệu năng desktop: Q670 Plus. Nếu đã chắc chắn cần 8 ổ, đừng bắt đầu với M13-N 6 SATA.

## 5. Mạng: 2.5GbE vs 10GbE

### 2.5GbE vs 10GbE NAS: khác biệt thực tế

- **M13-N:** dual 2.5GbE; có thể gắn NIC 10GbE qua khe PCIe x2 nhưng dùng khe duy nhất.
- **M8:** dual 2.5GbE cộng 10GbE onboard, cách đơn giản nhất.
- **Q670 Plus:** dual 2.5GbE có vPro; NIC 10G/25G qua PCIe 5.0 x16.
- **C246-N:** 3× 2.5GbE cộng 1GbE vPro; NIC 10G/40G qua PCIe 3.0 x16 nhưng chỉ một khe full-size.

2.5GbE đạt khoảng 312MB/s thực tế; 10GbE khoảng 1,25GB/s. Dual 2.5GbE hữu ích cho dự phòng, tách mạng quản trị/lưu trữ hoặc gộp link, nhưng không cho một client 5GbE. Phần lớn người dùng gia đình đủ với 2.5GbE; 10GbE đáng giá khi có switch và client 10G, dựng video trực tiếp trên NAS, pool NVMe/RAID nhanh, sao lưu thường xuyên hoặc nhiều người dùng nặng.

Khe PCIe x2 của M13-N đủ cho một NIC 10GbE nhưng chặn HBA. Trên M8, PCIe x1 dùng chung với WiFi M.2 E-Key. Q670 Plus và C246-N có x16 full-size cho NIC 10G hoặc HBA nhưng chỉ một khe.

**Lưu ý driver M8:** CWWK ghi controller 10GbE onboard không có driver FreeBSD chính thức (ảnh hưởng TrueNAS CORE). Hãy dùng TrueNAS SCALE, Proxmox hoặc Unraid trên Linux, kiểm tra kernel/switch và dùng cáp Cat6A/Cat7 để 10GBase-T ổn định.

## 6. Bộ nhớ và khả năng nâng cấp

- **M13-N:** 1× DDR4 SO-DIMM, tối đa 32GB, đơn kênh.
- **M8:** 1× DDR5 SO-DIMM, tối đa 48GB theo manual, đơn kênh.
- **Q670 Plus:** 2× DDR5 U-DIMM, tối đa 96GB, hai kênh.
- **C246-N:** 2× DDR4 UDIMM, ECC/không ECC, tối đa 64GB, hai kênh.

**Lợi thế chi phí DDR4 rất quan trọng với NAS gia đình.** M13-N dùng DDR4 SO-DIMM và C246-N dùng DDR4 UDIMM, thường rẻ hơn DDR5; M8 dùng DDR5 SO-DIMM và Q670 Plus dùng hai DDR5 U-DIMM. M13-N giữ tổng chi phí thấp nhờ DDR4, tản kèm sẵn và SATA trực tiếp. C246-N thêm DDR4 hai kênh và ECC tùy chọn cho TrueNAS/ZFS mà không phải trả giá DDR5. M8 có băng thông cao hơn nhưng chi phí cao và vẫn đơn kênh. Q670 Plus có hệ bộ nhớ mạnh nhất (96GB hai kênh) nhưng chi phí RAM cao nhất.

**Dung lượng:** 32GB đủ cho NAS 4–6 ổ nhỏ, Plex và vài container. 48GB có ích trên M8 nhưng kiểm tra phiên bản (một số trang ghi 32GB, manual ghi 48GB). 64GB ECC trên C246-N là điểm mạnh TrueNAS/ZFS. 96GB hai kênh trên Q670 Plus hợp Proxmox, nhiều VM và cơ sở dữ liệu.

## 7. Mở rộng PCIe và nâng cấp tương lai

M13-N dùng PCIe 3.0 với tín hiệu x2 trên khe x4 mở: đủ cho một NIC 10GbE hoặc card SATA đơn giản, không phải nền tảng băng thông cao. M8 chỉ có PCIe x1 dùng chung WiFi M.2 E-Key. Q670 Plus có PCIe 5.0 x16. C246-N kết hợp PCIe 3.0 x16 với bifurcation.

**C246-N** có thể thêm tối đa ba ổ NVMe bổ sung với adapter bifurcation tương thích và chế độ chia BIOS, hoặc gắn NIC 10G/40G hay GPU. NasBoost cung cấp [card mở rộng NasBoost CP4M-P NVMe](https://www.nasboost.com/vi/product/nasboost-cp4m-p-pcie-to-m-2-expansion-card/) và [HBA SAS NasBoost CP8S-12G](https://www.nasboost.com/vi/product/nasboost-cp8s-12g-lsi-3008-it-mode-hba-card/). Vì chỉ có một khe PCIe nên mỗi lần dùng một card; số NVMe nhận được phụ thuộc chế độ bifurcation của BIOS.

## 8. Điện năng và chi phí chạy 24/7

Chạy 24/7 thì điện năng chờ quan trọng nhất. M13-N (N150, dual 2.5GbE, 6 SATA, DDR4) dự kiến thấp nhất; số đo sẽ bổ sung sau bài test. M8 thêm 10GbE, mạch 8 SATA và DDR5 nên điện chờ cao hơn. Q670 Plus là lớp desktop cao nhất (nên dùng CPU dòng T). C246-N phụ thuộc CPU: dòng T 35W phù hợp 24/7 nhưng nền tảng cũ thường chờ cao hơn N150; bật C-state và ASPM trong BIOS.

**kWh/năm = công suất trung bình (W) × 24 × 365 ÷ 1000**

| Công suất trung bình | kWh/năm   | Chi phí/năm ở 0,30 €/kWh |
|----------------------|-----------|--------------------------|
| 10W                  | 87,6 kWh  | 26,28 €                  |
| 20W                  | 175,2 kWh | 52,56 €                  |
| 40W                  | 350,4 kWh | 105,12 €                 |
| 60W                  | 525,6 kWh | 157,68 €                 |
| 80W                  | 700,8 kWh | 210,24 €                 |

Giả định chạy 24/7, trung bình gồm ổ đĩa, giá 0,30 €/kWh. Thay bằng giá điện thực tế.

## 9. Tương thích hệ điều hành NAS

- **TrueNAS SCALE:** cả bốn đều được. C246-N có ECC và 8 SATA gốc hợp ZFS; Q670 Plus nên dùng kernel mới; N150 iGPU transcode trên M13-N/M8 (kiểm tra kernel); Q670 Plus cần CPU có iGPU.
- **Unraid:** cả bốn đều được. M13-N/JMB585 hot-swap; C246-N hợp 8 ổ; M8 cần xác nhận nhận đủ 8 cổng SATA; Q670 Plus không cần cáp breakout.
- **OpenMediaVault:** cả bốn hỗ trợ. Kiểm tra driver 10GbE trên M8 và kernel mới trên Q670 Plus.
- **Proxmox VE:** Q670 Plus mạnh nhất; C246-N là nền tảng ECC/Proxmox đáng tiền; M13-N/M8 cho tải nhẹ.

**Ghi chú:** Intel i226-V được hỗ trợ tốt trên Linux/Windows hiện đại. M8 chỉ khởi động UEFI (GPT) và không có driver FreeBSD chính thức cho 10GbE. vPro trên C246-N cần CPU tương thích (i5-8500/i7-8700, Xeon E); vPro trên Q670 Plus cần i5-1x500 trở lên có iGPU (không phải F). Trên N150 kiểm tra VT-d, WOL, tự bật nguồn và điều khiển quạt trong BIOS.

## 10. Tổng chi phí lắp NAS DIY

| Khoản mục          | NasBoost M13-N                | CWWK M8 (N150)                | CWWK Q670 Plus             | NASBOOST C246-N                    |
|--------------------|-------------------------------|-------------------------------|----------------------------|------------------------------------|
| **Bo mạch chủ**    | **248,98 US$**                | **340,62 US$**                | **248,38 US$**             | **158,98 US$**                     |
| **CPU**            | N150 hàn sẵn                  | N150 hàn sẵn                  | Cần CPU LGA1700            | Cần CPU LGA1151                    |
| **Tản nhiệt**      | Kèm sẵn                       | Xác nhận                      | Mua riêng                  | Mua riêng                          |
| **RAM**            | 1× DDR4 SO-DIMM rẻ nhất       | 1× DDR5 SO-DIMM đắt hơn       | 2× DDR5 U-DIMM đắt nhất    | 2× DDR4 UDIMM ECC tùy chọn, rẻ hơn |
| **Cáp SATA**       | Trực tiếp, không cần breakout | Cần 2× cáp SFF-8643           | Trực tiếp                  | Trực tiếp                          |
| **10GbE**          | Thêm NIC nếu cần              | 10GbE onboard                 | Thêm NIC nếu cần           | Thêm NIC nếu cần, còn khe x16      |
| **Nguồn**          | ATX tiêu chuẩn                | ATX, kiểm tra phiên bản       | ATX 24+8, 500W+ cho 8 ổ    | ATX 24+4                           |
| **Vị thế chi phí** | Thấp nhất cho 4–6 ổ tiết kiệm | Cao hơn do bo mạch, DDR5, cáp | Cao nhất cho 8 ổ hiệu năng | Giá trị cao cho 8 ổ ECC            |

- **M13-N:** 248,98 US$ + tản kèm + DDR4 rẻ + không cáp breakout = tổng chi phí tốt nhất cho 4–6 ổ.
- **M8:** 340,62 US$ + DDR5 + cáp SFF-8643; chỉ đáng nếu bắt buộc 8 ổ và 10GbE onboard.
- **Q670 Plus:** 248,38 US$ gần M13-N nhưng thêm CPU, tản, hai DDR5 U-DIMM và nguồn lớn khiến tổng cao hơn nhiều. Dành cho hiệu năng và mở rộng.
- **C246-N:** 158,98 US$ + CPU/tản, nhưng DDR4 rẻ và ECC tùy chọn tạo giá trị 8 ổ ECC tốt. CP2M/CP4M là tùy chọn thêm.

Cũng tính switch 10GbE, cáp Cat6A/Cat7, HBA, khay ổ và 3–5 năm tiền điện.

## 11. Nên chọn bo mạch NAS nào?

### NAS gia đình tiết kiệm điện và chi phí

**NasBoost M13-N** — N150, 6 SATA hot-swap, dual 2.5GbE, DDR4 SO-DIMM, tản kèm, Mini-ITX 17×17cm. Hợp TrueNAS SCALE, Unraid, OMV 4–6 ổ.

### NAS 8 ổ

**C246-N** cho 8 SATA gốc, ECC và giá trị; **M8 (N150)** cho 8 ổ + 10GbE onboard + tiết kiệm điện; **Q670 Plus** cho NVMe nhanh nhất và hiệu năng desktop. M13-N không phù hợp 8 ổ.

### 10GbE

**M8** đơn giản nhất với 10GbE onboard. Nếu chỉ cần thêm 10GbE cho case 6 ổ: **M13-N + NIC 10GbE**. Nếu cần 10G/40G + ECC + 8 SATA gốc: **C246-N**. Nếu cần 10G/25G + hiệu năng desktop: **Q670 Plus**.

### Ảo hóa và homelab

**Q670 Plus** mạnh nhất cho Proxmox và nhiều VM. **C246-N** là nền tảng ECC/Proxmox đáng tiền với 64GB DDR4 hai kênh và PCIe x16. M13-N/M8 hợp Docker nhẹ và vài VM.

### Mở rộng lâu dài

**Q670 Plus**: CPU tùy chọn, 96GB RAM, ba M.2, PCIe 5.0 x16. **C246-N**: 8 SATA gốc, ba M.2 x4, ECC và PCIe x16 bifurcation giá thấp. M13-N dừng ở 6 SATA/32GB/một khe x2; M8 chuyên biệt cho 8 SATA + 10GbE.

## 12. Kết luận

- **NasBoost M13-N:** cân bằng tốt nhất giữa điện thấp, chi phí thấp và 6 ổ dual 2.5GbE. Ưu: 248,98 US$, DDR4 rẻ, tản kèm, hot-swap SATA, 3 header quạt, hỗ trợ tản 115X. Nhược: 5/6 SATA qua JMB585, 32GB đơn kênh, M.2 PCIe 3.0 x1, một khe PCIe x2, không có 10GbE onboard.
- **CWWK M8 (N150):** kết hợp 8 ổ + 10GbE onboard + điện thấp. Ưu: 10GbE onboard, dual 2.5GbE, 8 SATA. Nhược: 340,62 US$, chi phí DDR5, cáp SFF-8643, PCIe x1 dùng chung WiFi, không có driver FreeBSD chính thức cho 10GbE.
- **CWWK Q670 Plus:** hiệu năng và mở rộng tốt nhất. Ưu: 248,38 US$, 8 SATA gốc, ba M.2, DDR5 hai kênh tối đa 96GB, PCIe 5.0 x16, vPro. Nhược: cần CPU, tản và hai DDR5 U-DIMM; tổng chi phí và điện cao; chỉ hai header quạt.
- **NASBOOST C246-N:** giá trị 8 ổ/ECC/mở rộng tốt nhất. Ưu: 158,98 US$, 8 SATA gốc, ba M.2 PCIe 3.0 x4, DDR4 ECC tối đa 64GB, 3× 2.5GbE cộng vPro 1GbE, PCIe 3.0 x16 bifurcation, 3 header quạt. Nhược: cần CPU và tản riêng, LGA1151 cũ, điện tùy CPU, một khe PCIe, mở rộng NVMe phụ thuộc BIOS.

Với phần lớn NAS gia đình 6 ổ tiết kiệm điện, M13-N là lựa chọn vừa tầm; 8 ổ 10GbE chọn M8; 8 ổ ECC chọn C246-N; hiệu năng và mở rộng tối đa chọn Q670 Plus. **Bo mạch chủ NAS DIY tốt nhất** là bo mạch khớp với số ổ, mạng, nhu cầu ECC, phần mềm và ngân sách. Xem thêm hướng dẫn chọn theo tải công việc: [cách chọn bo mạch chủ NAS theo tải công việc](https://www.nasboost.com/vi/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/).
