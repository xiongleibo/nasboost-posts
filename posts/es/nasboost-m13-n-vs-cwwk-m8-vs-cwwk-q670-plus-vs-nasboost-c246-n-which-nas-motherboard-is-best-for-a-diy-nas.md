---
title: "NASBOOST M13-N vs. CWWK M8 vs. CWWK Q670 Plus vs. NASBOOST C246-N: ¿Qué placa base NAS es mejor para un NAS DIY?"
lang: "es"
slug: "nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas"
canonical_url: "https://www.nasboost.com/es/nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas/"
tags: ["homelab", "NAS", "NAS DIY", "placa base NAS", "selección de hardware"]
---

## 1. Introducción: placa base NAS para el hogar

Esta comparativa NASBOOST M13-N vs. CWWK M8 vs. CWWK Q670 Plus vs. NASBOOST C246-N se centra en un escenario: un **NAS doméstico** de 4–8 bahías para compartir archivos y copias de seguridad, Plex/Jellyfin, algunos contenedores Docker y una o dos VM ligeras, funcionando 24/7. Servidores de rack empresariales, virtualización pesada e IA local quedan fuera del alcance.

- [**NasBoost M13-N**](https://www.nasboost.com/es/product/nasboost-m13-n-nas-motherboard-itx/) — Intel N150, 6 SATA con hot-swap, doble 2,5GbE, DDR4 SO-DIMM, Mini-ITX, disipador incluido. **248,98 US$**.
- [**CWWK M8 (N150)**](https://cwwk.com/products/nas-storage-cwwk-nas-motherboard-m8) — Intel N150, 8 SATA por 2× SFF-8643, doble 2,5GbE más 10GbE integrado, DDR5 SO-DIMM. **340,62 US$**.
- [**CWWK Q670 Plus**](https://www.cwwkipc.com/product/nas-storage/nas-motherboard/nas-b-q670-plus/) — plataforma LGA1700 Q670, 8 SATA nativos, tres M.2, DDR5 de doble canal, PCIe 5.0 x16. **248,38 US$**.
- [**NASBOOST C246-N**](https://www.nasboost.com/es/product/nasboost-c246-n-nas-motherboard-itx/) — LGA1151 C246, 8 SATA nativos, tres M.2 PCIe 3.0 x4, DDR4 ECC, 3× 2,5GbE más 1GbE vPro, PCIe 3.0 x16 con bifurcación. **158,98 US$**.

**Nota de precios:** Los precios son precios base en dólares estadounidenses en el momento de la publicación; impuestos y envío se calculan al finalizar la compra.

**Respuesta corta:** El **NasBoost M13-N** es la mejor opción para la mayoría de NAS domésticos de 6 bahías y bajo consumo. Elige el **CWWK M8 (N150)** para 8 bahías con 10GbE integrado, el **NASBOOST C246-N** por relación precio-valor con ECC y ampliación, y el **CWWK Q670 Plus** para máximo rendimiento y futuro.

![Placa base NAS NasBoost M13-N N150 de 6 bahías](https://www.nasboost.com/wp-content/uploads/MI13-N_main1.png)

NasBoost M13-N: placa base NAS Mini-ITX Intel N150 con 6× SATA, doble 2,5GbE y DDR4 SO-DIMM.

## 2. Especificaciones comparadas

| Característica      | NasBoost M13-N                                            | CWWK M8 (N150)                                         | CWWK Q670 Plus                                | NASBOOST C246-N                                            |
|---------------------|-----------------------------------------------------------|--------------------------------------------------------|-----------------------------------------------|------------------------------------------------------------|
| **Precio placa**    | **248,98 US$**                                            | **340,62 US$**                                         | **248,38 US$**                                | **158,98 US$**                                             |
| **CPU**             | Intel N150, 4C/4T, hasta 3,6GHz                           | Intel N150, 4C/4T, hasta 3,6GHz                        | LGA1700, Intel 12ª/13ª/14ª gen., Q670         | LGA1151, Xeon E-2100/E-2200, Core 8ª/9ª gen., C246         |
| **Consumo CPU**     | TDP 6W                                                    | TDP 6W                                                 | 65W recomendado, hasta 125W                   | Según CPU; se recomienda serie T                           |
| **Memoria**         | 1× DDR4 SO-DIMM, máx. 32GB, un canal                      | 1× DDR5 SO-DIMM 4800, máx. 48GB según manual, un canal | 2× DDR5 U-DIMM, doble canal, máx. 96GB        | 2× DDR4 UDIMM, ECC/no ECC, doble canal, máx. 64GB          |
| **SATA**            | 6× SATA 3.0 (1 nativo + 5 vía JMB585), hot-swap           | 8× SATA 3.0 vía 2× SFF-8643                            | 8× SATA 3.0 nativos                           | 8× SATA 3.0 nativos                                        |
| **M.2 NVMe**        | 2× M.2 NVMe, PCIe 3.0 x1                                  | 2× M.2 2280 NVMe, PCIe 3.0 x1                          | 3× M.2: 2× PCIe 4.0 x4 + 1× PCIe 3.0 x4       | 3× M.2 2280 NVMe, PCIe 3.0 x4                              |
| **Red**             | 2× Intel i226-V 2,5GbE                                    | 2× Intel i226-V 2,5GbE + 1× 10GbE                      | 2× Intel i226-V/i226-LM 2,5GbE, vPro          | 3× Intel i226-V 2,5GbE + 1× Intel i219-LM 1GbE, vPro       |
| **PCIe**            | 1× PCIe 3.0 x4 abierto, señal x2                          | 1× PCIe x1, compartido con WiFi M.2 E-Key              | 1× PCIe 5.0 x16                               | 1× PCIe 3.0 x16, bifurcación                               |
| **Visual**          | HDMI 2.0 + DP 1.2, 4K@60Hz                                | HDMI + DP, 4K@60Hz                                     | HDMI 2.0 + DP 1.4, 4K@60Hz                    | 2× HDMI                                                    |
| **Ventiladores**    | 3× 4-pin: 1 CPU + 2 SYS                                   | 1 CPU + 1 SYS                                          | 1 CPU + 1 SYS                                 | 3× 4-pin: 1 CPU + 2 SYS                                    |
| **Alimentación**    | ATX 24+4                                                  | ATX según manual                                       | ATX 24+8, 500W+ recomendado para 8 discos     | ATX 24+4                                                   |
| **Disipador**       | 115X, incluido                                            | Confirmar con el vendedor                              | 115X/1700, CPU y disipador aparte             | 115X, CPU y disipador aparte                               |
| **Factor de forma** | Mini-ITX, 17×17cm                                         | Mini-ITX, 170×170mm según manual                       | Mini-ITX, 17×17cm                             | Mini-ITX, 17×17cm                                          |
| **Sistemas**        | TrueNAS, Unraid, OMV, Proxmox, ESXi, Linux, fnOS, Windows | TrueNAS, Unraid, OMV, PVE, Windows, Linux; solo UEFI   | TrueNAS, Unraid, OMV, Proxmox, Linux, Windows | Windows, Synology, Unraid, TrueNAS, PVE, ESXi, Linux, fnOS |

**Idea clave:** La M13-N es la placa NAS Mini-ITX más sencilla para 4–6 bahías, con DDR4 económico y disipador incluido. La CWWK M8 NAS motherboard es la única con 10GbE integrado, pero cuesta más y usa DDR5 más cables breakout. La CWWK Q670 NAS motherboard ofrece el mayor rendimiento y expansión, mientras la C246-N tiene el precio de placa más bajo con 8 SATA nativos, ECC y bifurcación PCIe. Las especificaciones de CWWK siguen el [manual oficial M8](https://www.cwwkipc.com/wp-content/uploads/2026/03/CWWK-NAS-B-M8-White-10GbE-8-Bay-NAS-Motherboard-User-BIOS-Manual.pdf) y el [manual Q670 Plus](https://www.cwwkipc.com/wp-content/uploads/2026/04/CWWK-NAS-B-Q670-Plus.pdf); verifica la revisión exacta antes de comprar.

## 3. Rendimiento de CPU y eficiencia energética

M13-N y M8 usan el [**Intel N150**](https://www.intel.com/content/www/us/en/products/sku/236846/intel-processor-n150-6m-cache-up-to-3-60-ghz/specifications.html) (4 núcleos / 4 hilos) para sistemas siempre encendidos. Q670 Plus es la plataforma de escritorio LGA1700 y el techo de rendimiento. C246-N usa LGA1151 con Xeon E-2100/E-2200 y Core de 8ª/9ª gen.; para 24/7 conviene una serie T como i5-8500T.

- **Archivos:** las cuatro son suficientes; el límite está en red y discos.
- **Plex/Jellyfin:** N150 con transcodificación 4K por hardware; C246-N con Quick Sync (CPU con iGPU); Q670 Plus necesita CPU sin sufijo F.
- **Docker:** M13-N y M8 mueven contenedores como Pi-hole, Immich, Home Assistant y Nextcloud con RAM suficiente.
- **Virtualización:** M13-N/M8 para pocas VM ligeras; C246-N como plataforma Proxmox/ECC; Q670 Plus para varias VM y bases de datos.
- **Cargas pesadas:** compilación, CAD, IA local y muchas VM van al Q670 Plus.

La **mejor placa NAS N150** para un servidor doméstico de bajo consumo está en esta clase N150, pero 6W de TDP no equivalen a 6W del sistema completo: influyen NICs, RAM, discos, ventiladores y fuente.

## 4. Almacenamiento: 6 SATA vs. 8 SATA

- **M13-N:** 6× SATA 3.0 (1 nativo + 5 vía JMB585), **hot-swap SATA compatible**, conectores directos sin cables breakout: ideal como **placa NAS 6 SATA** para 4–6 bahías.
- **M8:** 8× SATA 3.0 vía 2× SFF-8643; requiere dos cables breakout.
- **Q670 Plus:** 8× SATA 3.0 nativos con conectores directos.
- **C246-N:** 8× SATA 3.0 nativos al menor precio de placa: gran **placa NAS 8 SATA** por relación precio-valor.

<!--THE END-->

- **M13-N:** 2× M.2 NVMe PCIe 3.0 x1 para sistema, espejo o caché ligera.
- **M8:** 2× M.2 2280 NVMe PCIe 3.0 x1.
- **Q670 Plus:** 3× M.2, dos PCIe 4.0 x4 y uno PCIe 3.0 x4: la plataforma NVMe más rápida.
- **C246-N:** 3× M.2 2280 NVMe PCIe 3.0 x4, más ancho de banda y ranuras que M13-N/M8 a menor precio que Q670 Plus.

Para RAID, ZFS y Unraid, la M13-N no tiene RAID hardware y usa RAID software; el JMB585 es compatible con NAS Linux y hot-swap. La C246-N con ECC y 8 SATA nativos encaja en TrueNAS/ZFS y Unraid de 8 bahías. Q670 Plus para pools NVMe rápidos y virtualización; M8 para 8 bahías con 10GbE y expansión PCIe limitada.

**Elección 4–8 bahías:** 4–6 bajo consumo y coste: M13-N. 8 con 10GbE integrado: M8. 8 con SATA nativo y ECC: C246-N. 8 con NVMe rápido y rendimiento de escritorio: Q670 Plus. Si ya necesitas 8 discos, no empieces por la M13-N de 6 SATA.

## 5. Red: 2,5GbE vs. 10GbE

### 2,5GbE vs. 10GbE NAS: qué cambia en la práctica

- **M13-N:** doble 2,5GbE; se puede añadir una NIC 10GbE por el slot PCIe x2, ocupando el único slot.
- **M8:** doble 2,5GbE más 10GbE integrado, la vía más simple a un NAS 10GbE.
- **Q670 Plus:** doble 2,5GbE con vPro; NIC 10G/25G por PCIe 5.0 x16.
- **C246-N:** 3× 2,5GbE más 1GbE vPro; NIC 10G/40G por PCIe 3.0 x16, pero solo una ranura full-size.

2,5GbE ofrece unos 312MB/s reales; 10GbE unos 1,25GB/s. El doble 2,5GbE sirve para redundancia, redes separadas o agregación, pero no da 5GbE a un solo cliente. Para la mayoría 2,5GbE basta; 10GbE tiene sentido con switch y cliente 10G, edición de vídeo en el NAS, arrays NVMe/RAID rápidos, copias frecuentes entre servidores o varios usuarios intensivos.

El slot PCIe x2 de la M13-N acepta una NIC 10GbE pero bloquea un HBA. En la M8, PCIe x1 comparte señal con WiFi M.2 E-Key. Q670 Plus y C246-N tienen un x16 full-size para NIC 10G o HBA, pero solo una ranura.

**Nota de controlador M8:** CWWK indica que el controlador 10GbE integrado no tiene soporte oficial de controlador FreeBSD (afecta a TrueNAS CORE). Usa TrueNAS SCALE, Proxmox o Unraid basados en Linux, verifica kernel y switch, y emplea cable Cat6A o Cat7 para 10GBase-T estable.

## 6. Memoria y ampliación

- **M13-N:** 1× DDR4 SO-DIMM, máx. 32GB, un canal.
- **M8:** 1× DDR5 SO-DIMM, máx. 48GB según manual, un canal.
- **Q670 Plus:** 2× DDR5 U-DIMM, máx. 96GB, doble canal.
- **C246-N:** 2× DDR4 UDIMM, ECC/no ECC, máx. 64GB, doble canal.

**La ventaja de coste de DDR4 importa en un NAS doméstico.** M13-N usa DDR4 SO-DIMM y C246-N DDR4 UDIMM, más baratos que DDR5; M8 usa DDR5 SO-DIMM y Q670 Plus dos DDR5 U-DIMM. La M13-N mantiene bajo el coste total con DDR4, disipador incluido y SATA directo. La C246-N añade doble canal DDR4 y ECC opcional para TrueNAS/ZFS sin precios DDR5. La M8 tiene más ancho de banda pero mayor coste y sigue en un canal. La Q670 Plus tiene el mejor subsistema (96GB doble canal) al mayor coste de RAM.

**Capacidad:** 32GB bastan para un NAS pequeño de 4–6 bahías, Plex y varios contenedores. 48GB ayudan en M8, pero verifica revisión (algunas páginas dicen 32GB y el manual 48GB). 64GB ECC en C246-N es un gran argumento TrueNAS/ZFS. 96GB doble canal en Q670 Plus van bien a Proxmox, varias VM y bases de datos.

## 7. Expansión PCIe y futuro

La M13-N usa PCIe 3.0 con señal x2 en una ranura x4 abierta: suficiente para una NIC 10GbE o una tarjeta SATA sencilla, no para alto ancho de banda. La M8 solo tiene PCIe x1 compartido con WiFi M.2 E-Key. La Q670 Plus ofrece PCIe 5.0 x16. La C246-N combina PCIe 3.0 x16 con bifurcación.

La **C246-N** puede añadir hasta tres discos NVMe extra con un adaptador de bifurcación compatible y el modo split de la BIOS, o aceptar una NIC 10G/40G o una GPU. NasBoost ofrece la [tarjeta NasBoost CP4M-P NVMe](https://www.nasboost.com/es/product/nasboost-cp4m-p-pcie-to-m-2-expansion-card/) y el [HBA SAS NasBoost CP8S-12G](https://www.nasboost.com/es/product/nasboost-cp8s-12g-lsi-3008-it-mode-hba-card/). Al haber una sola ranura PCIe, solo se usa una tarjeta a la vez; la detección NVMe depende del modo de bifurcación de la BIOS.

## 8. Consumo eléctrico y coste 24/7

En 24/7 manda el consumo en reposo. La M13-N (N150, doble 2,5GbE, 6 SATA, DDR4) debería ser la más baja; los datos medidos se añadirán tras la prueba. La M8 suma 10GbE, electrónica de 8 SATA y DDR5, por lo que consumirá más en reposo. La Q670 Plus es la clase más alta (usar serie T). La C246-N depende de la CPU: una serie T de 35W sirve para 24/7, pero las plataformas antiguas suelen consumir más en reposo que N150; activa C-state y ASPM en BIOS.

**kWh anuales = vatios promedio × 24 × 365 ÷ 1000**

| Consumo promedio | kWh/año   | Coste/año a 0,30 €/kWh |
|------------------|-----------|------------------------|
| 10W              | 87,6 kWh  | 26,28 €                |
| 20W              | 175,2 kWh | 52,56 €                |
| 40W              | 350,4 kWh | 105,12 €               |
| 60W              | 525,6 kWh | 157,68 €               |
| 80W              | 700,8 kWh | 210,24 €               |

Supone 24/7, media con discos y 0,30 €/kWh. Sustituye por tu tarifa.

## 9. Compatibilidad con sistemas NAS

- **TrueNAS SCALE:** las cuatro sirven. C246-N con ECC y 8 SATA nativos para ZFS; Q670 Plus con kernel reciente; iGPU N150 para transcodificar en M13-N/M8; Q670 Plus necesita CPU con iGPU.
- **Unraid:** las cuatro sirven. M13-N/JMB585 con hot-swap; C246-N para 8 bahías; en M8 confirmar los 8 puertos SATA; Q670 Plus sin cables breakout.
- **OpenMediaVault:** todas compatibles; revisar driver 10GbE en M8 y kernel nuevo en Q670 Plus.
- **Proxmox VE:** Q670 Plus es la más potente; C246-N es una plataforma ECC económica; M13-N/M8 para cargas ligeras.

**Notas:** Intel i226-V está bien soportado en Linux/Windows modernos. La M8 arranca solo en UEFI (GPT) y no tiene controlador FreeBSD oficial para 10GbE. vPro de C246-N requiere CPU compatible (i5-8500/i7-8700, Xeon E); vPro de Q670 Plus requiere i5-1x500+ con iGPU (no F). En N150 revisa VT-d, WOL, encendido automático y control de ventiladores en BIOS.

## 10. Coste total de un NAS DIY

| Concepto              | NasBoost M13-N              | CWWK M8 (N150)                    | CWWK Q670 Plus                      | NASBOOST C246-N                         |
|-----------------------|-----------------------------|-----------------------------------|-------------------------------------|-----------------------------------------|
| **Placa base**        | **248,98 US$**              | **340,62 US$**                    | **248,38 US$**                      | **158,98 US$**                          |
| **CPU**               | N150 soldado                | N150 soldado                      | CPU LGA1700 necesaria               | CPU LGA1151 necesaria                   |
| **Disipador**         | Incluido                    | Confirmar                         | Aparte                              | Aparte                                  |
| **Memoria**           | 1× DDR4 SO-DIMM, más barata | 1× DDR5 SO-DIMM, más cara         | 2× DDR5 U-DIMM, la más cara         | 2× DDR4 UDIMM, ECC opcional, más barata |
| **Cables SATA**       | Directos, sin breakout      | 2× cables SFF-8643                | Directos                            | Directos                                |
| **10GbE**             | NIC opcional                | 10GbE integrado                   | NIC opcional                        | NIC opcional, x16 libre                 |
| **Fuente**            | ATX estándar                | ATX, verificar revisión           | ATX 24+8, 500W+ para 8 discos       | ATX 24+4                                |
| **Posición de coste** | La más baja en 4–6 bahías   | Más alta por placa, DDR5 y cables | La más alta en 8 bahías/rendimiento | Gran valor en 8 bahías con ECC          |

- **M13-N:** 248,98 US$ + disipador + DDR4 barato + sin cables = mejor coste total para 4–6 bahías.
- **M8:** 340,62 US$ + DDR5 + cables SFF-8643; solo merece la pena si necesitas 8 bahías y 10GbE integrado.
- **Q670 Plus:** 248,38 US$ parecen cercanos a la M13-N, pero CPU, disipador, dos DDR5 U-DIMM y fuente mayor encarecen mucho el conjunto.
- **C246-N:** 158,98 US$ + CPU/disipador, con DDR4 barato y ECC opcional; gran placa 8 bahías ECC. CP2M/CP4M son extras opcionales.

Presupuesta también switch 10GbE, cable Cat6A/Cat7, HBA, bandejas y 3–5 años de electricidad.

## 11. ¿Qué placa NAS elegir?

### Mejor NAS doméstico de bajo consumo y coste

**NasBoost M13-N** — N150, 6 SATA con hot-swap, doble 2,5GbE, DDR4 SO-DIMM, disipador incluido y Mini-ITX de 17×17cm. Ideal para TrueNAS SCALE, Unraid u OMV de 4–6 bahías.

### Mejor NAS de 8 bahías

**C246-N** para 8 SATA nativos, ECC y precio-valor; **M8 (N150)** para 8 bahías con 10GbE integrado y bajo consumo; **Q670 Plus** para NVMe rápido y rendimiento de escritorio. La M13-N no sirve para 8 bahías.

### Mejor para 10GbE

**M8** es la vía más simple con 10GbE integrado. Para una caja de 6 bahías que solo necesita 10GbE: **M13-N + NIC 10GbE**. Para 10G/40G con ECC y 8 SATA nativos: **C246-N**. Para 10G/25G con rendimiento de escritorio: **Q670 Plus**.

### Mejor para virtualización y homelab

**Q670 Plus** es la más potente para Proxmox y varias VM. **C246-N** es una plataforma ECC/Proxmox muy rentable con 64GB DDR4 de doble canal y PCIe x16. M13-N y M8 para Docker ligero y pocas VM.

### Mejor para ampliación a largo plazo

**Q670 Plus**: CPUs opcionales, 96GB RAM, tres M.2 y PCIe 5.0 x16. **C246-N**: 8 SATA nativos, tres M.2 x4, ECC y bifurcación PCIe x16 a bajo precio. M13-N se queda en 6 SATA/32GB/una ranura x2; M8 se especializa en 8 SATA + 10GbE.

## 12. Veredicto final

- **NasBoost M13-N:** mejor equilibrio de bajo consumo, bajo coste total y 6 bahías con doble 2,5GbE. Pros: 248,98 US$, DDR4 barato, disipador incluido, hot-swap SATA, 3 cabeceras de ventilador. Contras: 5 de 6 SATA vía JMB585, 32GB de un canal, M.2 PCIe 3.0 x1, una ranura PCIe x2, sin 10GbE.
- **CWWK M8 (N150):** mejor combinación 8 bahías + 10GbE + bajo consumo. Pros: 10GbE integrado, doble 2,5GbE, 8 SATA. Contras: 340,62 US$, coste DDR5, cables SFF-8643, PCIe x1 compartido con WiFi, sin driver FreeBSD oficial para 10GbE.
- **CWWK Q670 Plus:** mejor rendimiento y expansión. Pros: 248,38 US$, 8 SATA nativos, tres M.2, DDR5 doble canal hasta 96GB, PCIe 5.0 x16, vPro. Contras: CPU, disipador y dos DDR5 U-DIMM necesarios; alto coste y consumo; solo dos cabeceras de ventilador.
- **NASBOOST C246-N:** mejor relación precio-valor en 8 bahías/ECC/expansión. Pros: 158,98 US$, 8 SATA nativos, tres M.2 PCIe 3.0 x4, DDR4 ECC hasta 64GB, 3× 2,5GbE más vPro 1GbE, PCIe 3.0 x16 con bifurcación, 3 cabeceras. Contras: CPU y disipador aparte, LGA1151 antiguo, consumo según CPU, una ranura PCIe, expansión NVMe según BIOS.

Para la mayoría de NAS domésticos de 6 bahías y bajo consumo, la M13-N es la medida correcta; para 8 bahías con 10GbE, la M8; para 8 bahías con ECC y valor, la C246-N; para máximo rendimiento y expansión, la Q670 Plus. La **mejor placa base NAS DIY** es la que encaja con tus discos, red, necesidad de ECC, software y presupuesto. Más sobre selección por carga: [cómo elegir una placa base NAS según la carga de trabajo](https://www.nasboost.com/es/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/).
