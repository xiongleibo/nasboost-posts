---
title: "Cómo elegir una placa base para NAS según la carga de trabajo (5 escenarios)"
lang: "es"
slug: "how-to-choose-a-nas-motherboard-by-workload-5-scenarios"
canonical_url: "https://www.nasboost.com/es/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/"
---

## I. Por qué la placa base es lo primero

**La versión corta:** en un montaje NAS, la placa base es el único componente que no se puede actualizar por separado más adelante. Fija de una sola vez el techo de toda la máquina: cuántos discos puedes conectar, a qué velocidad puede ir la red, cuánta memoria podrás instalar jamás y cuánta energía consume en reposo. Elegir la placa equivocada no es un problema de actualización, es un problema de reconstrucción. Por eso esta guía empieza por la placa base y luego le asigna cinco cargas de trabajo reales.

### 1.1 La placa base es la única decisión irreversible

Todas las demás piezas de un NAS se pueden cambiar. Un disco averiado se sustituye. Una caja que resulta demasiado pequeña se cambia por una mayor. La CPU va en un zócalo. El sistema operativo vive en un disco y se puede reinstalar. Incluso la fuente de alimentación es una pieza estándar que se puede actualizar en una tarde.

La placa base es distinta. Una vez montado un equipo alrededor de una placa concreta, quedan clavados cinco techos:

| Techo que queda fijado                  | Qué significa en la práctica                                                                                                                                                          |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Bahías de disco**                     | Los puertos SATA nativos determinan cuántos discos puedes conectar sin tarjeta de expansión. Seis puertos significan seis bahías, salvo que estés dispuesto a gastar una ranura PCIe. |
| **Ancho de banda de red**               | Las NIC integradas van soldadas. Una placa con solo 2,5GbE no se convierte en una placa 10GbE: solo puedes añadir una tarjeta si queda una ranura y líneas libres.                    |
| **Líneas de expansión**                 | Las líneas PCIe deben repartirse entre M.2, controladoras SATA y NIC. Si se las das todas al NVMe, puede que no quede ninguna para un HBA.                                            |
| **Techo de memoria**                    | El número de ranuras DIMM y la capacidad máxima del chipset fijan la memoria total. La memoria soldada queda fijada para siempre en el valor de fábrica.                              |
| **Consumo en reposo y factor de forma** | La plataforma de CPU y las dimensiones de la placa fijan el suelo de tu factura eléctrica y determinan qué cajas caben físicamente.                                                   |

Cambiar cualquiera de estos techos más adelante significa cambiar la placa base, y cambiar la placa base suele significar cambiar también la CPU y la memoria, y a veces la caja. En la práctica, la placa equivocada no es una vía de actualización, es una reconstrucción.

### 1.2 Qué ocurre si eliges la placa al final

El fallo más común no es comprar una placa mala. Es comprar una placa buena en el orden equivocado. Tres patrones se repiten constantemente:

- **La trampa de las bahías.** Compras primero una caja de 8 bahías y luego eliges una placa Mini-ITX con solo seis puertos SATA porque tiene el consumo en reposo más bajo. Dos bahías quedan vacías hasta que compras una tarjeta de expansión, y la única ranura libre es el M.2 que ya habías reservado para la caché.
- **La trampa del ancho de banda.** Eliges una placa porque su CPU da buenos resultados en los benchmarks y luego descubres que tiene un único puerto 2,5GbE. Dos editores no pueden tirar de líneas de tiempo 4K a la vez por un solo enlace 2,5GbE, así que necesitas una tarjeta 10GbE, pero la ranura PCIe restante es x1.
- **La trampa de la memoria.** Una placa compacta con 32GB soldados parece perfecta para un servidor multimedia. Dos años después se espera que la máquina ejecute también unas cuantas VM, y los 32GB se convierten en un muro que ningún dinero puede superar.

Los tres casos comparten la misma causa raíz: la decisión de la placa base se tomó antes de entender la carga de trabajo. Corregirlo después es caro siempre.

### 1.3 El orden correcto: carga → restricciones → parámetros → placa

El método que se usa aquí es deliberadamente lo contrario de comparar fichas técnicas una al lado de otra:

1. **Declara la carga de trabajo.** No «un NAS», sino «un servidor Plex más copia de fotos para una familia de cuatro», o «un array de edición 4K compartido por dos estaciones de trabajo».
2. **Extrae las restricciones duras.** Deriva cuatro cifras no negociables de la carga de trabajo: bahías necesarias ahora y dentro de tres años, rendimiento de red sostenido, techo de memoria y si el ECC es obligatorio.
3. **Ordena los parámetros.** Las restricciones no son iguales. En un despacho jurídico el ECC manda sobre todo; en multimedia doméstico, el consumo en reposo va primero. El orden decide qué especificación miras primero.
4. **Filtra las placas.** Una vez fijadas las restricciones y ordenadas las prioridades, solo unas pocas placas cumplen, y la elección restante pasa a ser una cuestión de presupuesto y esfuerzo de montaje en lugar de conjeturas.

Las secciones II a VI aplican este método a cinco escenarios concretos. Cada una sigue la misma estructura: necesidades reales → prioridad de parámetros → umbrales cuantificados → lista de comprobación → para quién no es esta opción.

### 1.4 Dónde entra el RAID en esta secuencia

Hay una dependencia que va por delante de la placa base: el nivel de RAID. La elección de RAID determina la capacidad útil, la capacidad útil determina cuántos discos necesitas, y el número de discos es el primer filtro en la selección de la placa base. Si el nivel de RAID aún no está decidido, lee primero nuestra [guía completa de RAID para NAS](https://www.nasboost.com/es/the-complete-nas-raid-guide-secure-your-data-performance-2026/) y vuelve con un número de discos.

### 1.5 Vista rápida de los cinco escenarios

La tabla siguiente es una versión comprimida de las secciones II a VI. Encuentra tu fila y luego lee la sección correspondiente para el razonamiento y los umbrales exactos.

| Escenario                                                 | Bahías | Parámetros decisivos                                              | Tipo de plataforma                                |
|-----------------------------------------------------------|--------|-------------------------------------------------------------------|---------------------------------------------------|
| **1. Multimedia doméstico y copia de fotos**              | 4–6    | Consumo en reposo, transcodificación por hardware, doble 2,5GbE   | Plataforma integrada de bajo consumo              |
| **2. Edición de vídeo y producción**                      | 8–12   | Ancho de banda 10GbE, techo de memoria, líneas NVMe               | Plataforma de consumo / móvil de alto rendimiento |
| **3. Despachos jurídicos, asesorías y pequeños estudios** | 6–8    | Memoria ECC, gestión fuera de banda, estabilidad 24/7             | Plataforma con chipset de servidor                |
| **4. Homelab y virtualización**                           | 6+     | Número de núcleos e hilos, capacidad de memoria, número de NIC    | Plataforma multinúcleo de bajo consumo / consumo  |
| **5. IA local**                                           | 4–8    | Aceleración NPU o GPU, ancho de banda de memoria, líneas PCIe 4.0 | Plataforma más reciente con NPU                   |

### 1.6 Qué hacer si coinciden varios escenarios

Los despliegues reales son casi siempre híbridos: ejecutar Plex y un homelab, o editar vídeo mientras se archivan contratos de clientes. No promedies los requisitos. **Ordénalos.** El escenario con el mayor coste de fallo tiene prioridad, y el resto se degrada a «restricciones secundarias que no se deben violar».

- **La integridad de los datos manda sobre el rendimiento.** Si alguna parte de la carga de trabajo consiste en registros que no se pueden recrear, el ECC se convierte en un filtro duro, aunque el uso principal sea el streaming multimedia.
- **El ancho de banda manda sobre el número de núcleos.** Si dos editores van a golpear el array a la vez, el 10GbE no es negociable, aunque la máquina también ejecute contenedores.
- **A largo plazo, el techo de memoria manda sobre todo.** Una placa que nunca podrá superar los 32GB acabará siendo sustituida, por bien que encaje hoy.

## II. Escenario 1: Multimedia doméstico y copia de fotos

### NAS doméstico: necesidades reales

El uso típico es una biblioteca de películas y series servida por Plex o Jellyfin, la copia automática de fotos del móvil, la sincronización de documentos entre dispositivos y algún contenedor ligero para descargas. El equipo pasa la mayor parte del tiempo en reposo y solo se activa cuando alguien reproduce algo o llega una copia de seguridad. Por eso el consumo en reposo y el ruido importan más que la potencia bruta.

La transcodificación por hardware es la función que más condiciona la elección: si el cliente no soporta el códec original, el servidor debe convertir en tiempo real, y hacerlo por CPU satura incluso procesadores de gama media. La GPU integrada de Intel resuelve esto con Quick Sync a un consumo muy bajo.

### NAS doméstico: prioridad de parámetros

**Consumo en reposo &gt; transcodificación por hardware &gt; bahías &gt; red &gt; potencia de CPU.** Un procesador de 6 W con GPU integrada supera a un procesador de 65 W sin ella en este escenario, porque el segundo consume veinte veces más para hacer lo mismo.

### NAS doméstico: umbrales de parámetros

- CPU: **integrada de bajo consumo, ≤10 W de TDP**, con GPU Intel y Quick Sync
- Memoria: **16 GB como mínimo, 32 GB recomendable**; no hace falta ECC
- SATA nativo: **4–6 puertos**, más **1–2 NVMe** para el sistema y la caché
- Red: **doble 2,5GbE** para separar el tráfico de reproducción del de copia
- Consumo en reposo: **≤25 W con los discos en espera**
- Memoria: **ranuras** si prevés crecer; soldada solo si 32 GB son definitivos

### NAS doméstico: lista de comprobación

- Confirma que la GPU integrada soporta Quick Sync para los códecs que usas (HEVC, AV1)
- Confirma el consumo en reposo real de la placa, no solo el TDP de la CPU
- Confirma que la BIOS permite curvas de ventilador personalizadas para reducir ruido
- Confirma el número de puertos SATA nativos frente a los que aporta un controlador adicional
- Confirma que hay al menos un M.2 libre para el sistema operativo
- Confirma que la placa arranca sin teclado ni pantalla (headless)

**Para quién no es esta opción:** si vas a editar vídeo en 4K desde el NAS o a ejecutar varias máquinas virtuales, el techo de memoria y el ancho de banda de red de esta plataforma se quedan cortos. Pasa al escenario 2 o al 4.

Si quieres un punto de partida que ya cumpla estos umbrales, echa un vistazo a la [NasBoost M13-N](https://www.nasboost.com/es/product/nasboost-m13-n-nas-motherboard-itx/).

## III. Escenario 2: Edición de vídeo y producción

### NAS de edición: necesidades reales

Un equipo de edición no guarda archivos, los sirve en streaming a varias estaciones de trabajo al mismo tiempo. Mientras un editor reproduce una secuencia en 4K, otro exporta un proyecto y un tercero copia tarjetas de cámara. El cuello de botella deja de ser el disco y pasa a ser la red: con 2,5GbE el flujo se limita a unos 280 MB/s, suficiente para 1080p pero insuficiente para 4K nativo multipista.

La segunda restricción es la capacidad de proceso para las tareas auxiliares: proxies, transcodificación de entregas, generación de miniaturas y, cada vez más, indexación con IA. Aquí sí importa el número de núcleos.

### NAS de edición: prioridad de parámetros

**Red 10GbE &gt; núcleos de CPU &gt; bahías &gt; líneas PCIe libres &gt; consumo.** El consumo deja de ser relevante porque el equipo trabaja muchas horas al día y el coste energético es secundario frente al tiempo de los editores.

### NAS de edición: umbrales de parámetros

- Red: **10GbE nativo o una ranura PCIe libre de x4 o superior** para añadir una tarjeta
- CPU: **6 núcleos / 12 hilos como mínimo** para proxies y transcodificación simultánea
- Memoria: **64 GB como mínimo, 128 GB recomendable** para la caché ARC de ZFS
- SATA nativo: **8–12 puertos**, o 6 más un HBA en modo IT
- NVMe: **2–4 ranuras** para caché de lectura y almacenamiento de proyectos activos
- PCIe: **al menos una ranura x8 libre** después de la tarjeta de red

### NAS de edición: lista de comprobación

- Confirma el ancho real del enlace de red: 10GbE necesita también switch y estaciones compatibles
- Confirma cuántas líneas PCIe consume cada ranura M.2 y si queda margen para la tarjeta de red
- Confirma que la placa admite 128 GB de memoria con los módulos disponibles en el mercado
- Confirma el número de puertos SATA nativos frente a los que aporta un HBA
- Confirma que la refrigeración aguanta la carga sostenida de exportación
- Confirma que la BIOS permite arrancar desde NVMe sin penalizar los puertos SATA

### Cómo ampliar cuando 8 bahías no bastan

Cuando el archivo del proyecto supera los puertos nativos, se amplía por PCIe en lugar de cambiar de plataforma. Tres cosas importan al elegir la tarjeta:

- **Usa un HBA en modo IT o AHCI**, no una tarjeta RAID por hardware. ZFS necesita acceso directo a los discos para gestionar la redundancia y las sumas de comprobación, y el RAID por hardware bloquea esa capa.
- **Calcula el coste en líneas.** Un HBA de 8 puertos suele necesitar PCIe 3.0 x8; si la ranura solo ofrece x4, el ancho de banda se convierte en cuello de botella.
- **Prefiere SFF-8643 o SFF-8087 con cables breakout a 4× SATA**: se enrutan mucho mejor en una caja densa que los cables SATA individuales.

**Para quién no es esta opción:** la carga es edición 1080p en una única estación de trabajo sin acceso simultáneo; una plataforma 2,5GbE y un número menor de bahías ahorran dinero sin afectar al flujo de trabajo.

Si quieres un punto de partida que ya cumpla estos umbrales, echa un vistazo a la [NasBoost H670-N](https://www.nasboost.com/es/product/nasboost-h670-n-nas-motherboard-itx/).

## IV. Escenario 3: Despachos jurídicos, asesorías y pequeños estudios

### NAS para despacho y asesoría: necesidades reales

En un despacho jurídico o una asesoría, el NAS guarda archivos que no se pueden recrear: contratos firmados, expedientes, libros de clientes y correspondencia que puede tener que presentarse años después. El modelo de amenaza es completamente distinto al de un servidor doméstico. El rendimiento es irrelevante; **la corrupción silenciosa de datos** es el enemigo. Un disco que devuelve datos erróneos sin reportar un error puede destruir en silencio un contrato escaneado, y ninguna redundancia RAID lo detecta. Estos equipos suelen estar desatendidos en un cuarto de almacenamiento, así que la gestión remota no es un lujo: es lo que evita desplazarse a la oficina para pulsar un botón de encendido.

El número de bahías es modesto porque los datos son texto y escaneos, no vídeo. Seis a ocho bahías en RAID-Z2 o SHR-2 cubren años de crecimiento para un despacho de cinco a veinte personas, con espacio para instantáneas.

### NAS para despacho y asesoría: prioridad de parámetros

**Memoria ECC &gt; gestión remota fuera de banda &gt; estabilidad 24/7 &gt; bahías &gt; rendimiento.** ECC es la única defensa convencional contra la corrupción silenciosa a nivel de memoria, y las sumas de comprobación de extremo a extremo de ZFS solo rinden al máximo cuando la ruta de memoria está protegida.

### NAS para despacho y asesoría: umbrales de parámetros

- Memoria: **DDR4 ECC real obligatoria** — CPU, chipset y módulo deben soportarla
- Capacidad de memoria: **32 GB como mínimo, 64 GB recomendable**
- Gestión fuera de banda: **vPro o IPMI obligatorio** para recuperación sin pantalla
- SATA nativo: **6–8 puertos**, más **2–3 NVMe** para disco de arranque en espejo y caché
- Alimentación: **ATX estándar de 24 pines** para poder usar una fuente de servidor fiable
- Objetivo de disponibilidad: **24/7 con SAI y apagado ordenado** — un apagado sucio es la primera causa de corrupción del pool

### NAS para despacho y asesoría: lista de comprobación

- Confirma que la CPU soporta ECC (no todas las de una generación lo hacen: consulta la ficha oficial)
- Confirma que el chipset soporta ECC, no solo que la placa tenga ranuras ECC
- Confirma que los módulos son ECC UDIMM o RDIMM y coinciden con la especificación de la placa
- Confirma si la gestión fuera de banda es vPro o IPMI: configuración y coste difieren
- Confirma que el conector de alimentación es ATX de 24 pines y no propietario
- Confirma que la placa permite encendido automático tras un corte de corriente (opción de BIOS)

### El aspecto de cumplimiento

La memoria ECC protege frente a la corrupción silenciosa, las instantáneas frente al borrado accidental y el ransomware, y la replicación externa frente a incendios, robos e inundaciones. Juntas, las tres capas forman una cadena de protección auditable que un despacho puede presentar a clientes y aseguradoras. Al elegir la placa base, el soporte ECC es el primer eslabón de esa cadena y no se puede omitir.

**Para quién no es esta opción:** la carga es principalmente inferencia de IA o virtualización intensiva, donde las generaciones de CPU más antiguas típicas de las plataformas de chipset de servidor se convierten en el cuello de botella.

Si quieres un punto de partida que ya cumpla estos umbrales, echa un vistazo a la [NasBoost C246-N](https://www.nasboost.com/es/product/nasboost-c246-n-nas-motherboard-itx/).

## V. Escenario 4: Homelab — virtualización, router virtual, contenedores

### NAS para homelab: necesidades reales

Una placa para homelab tiene que sostener varias máquinas virtuales de Proxmox VE, una docena de contenedores Docker y, a menudo, un router virtual al mismo tiempo. Cada VM necesita su propia memoria, cada segmento de red necesita un puerto físico o etiquetado con VLAN, y todo el conjunto debe volver a arrancar tras un reinicio sin intervención manual. El número de núcleos e hilos determina cuántos servicios pueden convivir sin competir; la capacidad de memoria determina cuántas VM caben.

Este es el escenario donde el techo de memoria duele más. Un laboratorio tiende a crecer: la VM que añadiste para probar acaba siendo producción, y el contenedor que levantaste para un experimento acaba siendo algo de lo que depende la casa.

### NAS para homelab: prioridad de parámetros

**Núcleos e hilos &gt; capacidad de memoria &gt; número de NIC &gt; expansión PCIe.** Bajo esta carga, seis núcleos con 64 GB superan en todo a ocho núcleos con 16 GB.

### NAS para homelab: umbrales de parámetros

- CPU: **6 núcleos / 12 hilos como mínimo** para sostener la densidad de VM y contenedores
- Memoria: **64 GB como mínimo**, calculando unos 8 GB por VM más 8 GB para el hipervisor
- Red: **4 × 2,5GbE** para separar WAN, LAN, DMZ y gestión en puertos físicos independientes
- Almacenamiento: **6+ SATA** más **2 NVMe**: uno para el hipervisor y otro para las VM
- Refrigeración: **curvas de ventilador configurables obligatorias** cuando una CPU de 15 W y seis discos comparten una caja pequeña
- ECC: opcional, salvo que el laboratorio guarde también los datos del escenario 3

### NAS para homelab: lista de comprobación

- Confirma si el número de CPU se refiere a núcleos físicos o incluye hyperthreading: la densidad de VM depende de los hilos lógicos
- Confirma el número de ranuras DIMM y la capacidad máxima por módulo para calcular el techo real
- Confirma si las NIC son controladores independientes o comparten un chip switch: lo segundo afecta al router virtual
- Confirma el soporte de VT-d / AMD-Vi (necesario para passthrough PCIe)
- Confirma que la BIOS permite curvas de ventilador propias: la refrigeración en caja pequeña depende de ello
- Confirma que hay suficientes ranuras M.2 para separar el disco de arranque del almacenamiento de VM

**Para quién no es esta opción:** los requisitos de cumplimiento exigen ECC y la mayoría de plataformas de consumo no lo soportan. Pasa a los estándares del escenario 3.

Si quieres un punto de partida que ya cumpla estos umbrales, echa un vistazo a la [NasBoost M15-N](https://www.nasboost.com/es/product/nasboost-m15-n-nas-motherboard-itx/).

## VI. Escenario 5: IA local

### NAS para IA local: necesidades reales

Ejecutar la inferencia en local en lugar de enviar los datos a la nube: chat con modelos de lenguaje pequeños, etiquetado automático de fotos y documentos, detección de objetos, transcripción de voz y un endpoint de inferencia local para otros servicios del homelab. El rasgo que define esta carga es **demanda de cómputo a ráfagas más residencia permanente en memoria**: durante la inferencia la CPU o el acelerador se saturan, y en reposo los pesos del modelo siguen ocupando memoria. Compite por los mismos recursos que los servicios de almacenamiento, y por eso forzar la inferencia en la CPU ralentiza tanto el array como los servicios de red.

El número de bahías es bajo porque la presión de capacidad viene de los modelos y los conjuntos de datos, no de un gran archivo frío. Unos pocos terabytes de NVMe más un pool HDD modesto cubren la mayoría de instalaciones domésticas y de pequeña oficina.

### NAS para IA local: prioridad de parámetros

**Capacidad de aceleración de IA &gt; ancho de banda y capacidad de memoria &gt; líneas PCIe &gt; ancho de banda de red.** La velocidad de inferencia depende del rendimiento del acelerador y del ancho de banda de memoria, no del número de bahías; la red solo se convierte en cuello de botella cuando los conjuntos de datos o los modelos se traen de otra máquina.

### NAS para IA local: umbrales de parámetros

- Aceleración de IA: **una NPU integrada o una ranura PCIe libre de x8 o superior** para una GPU dedicada; sin ninguna de las dos, la inferencia cae en la CPU y va un orden de magnitud más lenta
- Memoria: **32 GB como mínimo a alta frecuencia**: el tiempo de carga del modelo y la latencia de inferencia siguen directamente el ancho de banda de memoria; 64 GB son aconsejables para modelos de más de 7B parámetros
- Techo de memoria: si la memoria va soldada, dimensiónala antes de comprar para el modelo más grande que vayas a ejecutar; no se puede corregir después
- PCIe: **líneas PCIe 4.0** para el NVMe que aloja modelos y conjuntos de datos, más margen para añadir una GPU
- Almacenamiento: **4–8 puertos SATA** bastan; la presión de capacidad en la IA local viene de modelos y conjuntos de datos, no de datos fríos masivos
- Red: **2,5GbE para empezar**, y pasar a 10GbE solo cuando los modelos o los conjuntos de datos se compartan entre máquinas

### NAS para IA local: lista de comprobación

- Confirma las unidades de cómputo (TOPS) de la NPU y los frameworks soportados: los ecosistemas de cada fabricante difieren mucho
- Confirma que el framework de inferencia objetivo (llama.cpp, ONNX Runtime, OpenVINO) soporta realmente ese acelerador; el rendimiento sobre el papel no es rendimiento utilizable
- Confirma si la memoria va soldada o en ranuras: la soldada debe dimensionarse por adelantado para el modelo más grande
- Confirma el número de líneas y la generación de la ranura PCIe; una GPU dedicada suele necesitar x8 o superior
- Confirma el número de ranuras NVMe: poner modelos y conjuntos de datos en discos mecánicos ralentiza notablemente la carga
- Confirma que la refrigeración sostiene cargas de inferencia largas y continuas

**Para quién no es esta opción:** la carga de IA necesita más de 32 GB de memoria o una GPU de centro de datos de tamaño completo; en ese caso sigue los estándares de alta expansión del escenario 2 y presupuesta una GPU dedicada.

## VII. Comparativa de parámetros entre escenarios

### 7.1 Los cinco escenarios en paralelo

| Parámetro                     | 1\. Multimedia                   | 2\. Edición de vídeo            | 3\. Despacho / asesoría | 4\. Homelab                    | 5\. IA local               |
|-------------------------------|----------------------------------|---------------------------------|-------------------------|--------------------------------|----------------------------|
| Bahías                        | 4–6                              | 8–12                            | 6–8                     | 6+                             | 4–8                        |
| Clase de CPU                  | Integrada de bajo consumo, ≤10 W | Multinúcleo de alto rendimiento | Gama servidor con ECC   | Muchos núcleos de bajo consumo | Con NPU o capacidad de GPU |
| Techo de memoria              | 32 GB                            | 64–128 GB                       | 64 GB ECC               | 64–128 GB                      | 32–64 GB                   |
| ECC                           | No necesario                     | No necesario                    | **Obligatorio**         | Opcional                       | No necesario               |
| Red                           | Dual 2,5GbE                      | **10GbE**                       | 3 × 2,5GbE              | 4 × 2,5GbE                     | 2,5GbE inicial             |
| NVMe                          | 2                                | 2–4                             | 3                       | 2                              | 2–4                        |
| Gestión fuera de banda        | Ninguna                          | Ninguna                         | **vPro / IPMI**         | Ninguna                        | Ninguna                    |
| Objetivo de consumo en reposo | ≤25 W                            | No crítico                      | No crítico              | ≤35 W                          | No crítico                 |

### 7.2 Cómo decidir cuando los parámetros entran en conflicto

Cuando dos escenarios tiran de los parámetros en direcciones opuestas, decide en este orden:

1. **ECC primero.** Si algún dato no se puede recrear, ECC es un filtro duro y todo lo demás se ajusta a su alrededor.
2. **Techo de memoria segundo.** Una configuración de memoria soldada o limitada no se puede remediar después; el ancho de banda y la CPU todavía tienen soluciones.
3. **Red tercero.** A veces se puede añadir 10GbE con una NIC PCIe, pero solo si queda una ranura y líneas libres.
4. **Consumo y formato al final.** Afectan al coste y al ruido, no a la capacidad.

## VIII. Errores habituales en todos los escenarios

1. **Contar puertos SATA sin contar líneas PCIe.** Un adaptador M.2 a SATA consume líneas que necesita una NIC 10GbE. Calcula el presupuesto total de líneas antes de comprar cualquier tarjeta de expansión.
2. **Suponer que una ranura ECC implica soporte ECC.** ECC requiere que CPU, chipset y módulo lo soporten: no puede faltar ninguno de los tres.
3. **Ignorar el modelo de la NIC.** El Intel i226-V se elige por su estabilidad bajo carga sostenida; los controladores 2,5GbE de marcas desconocidas son una fuente habitual de caídas de enlace y problemas de driver en sistemas NAS basados en Linux.
4. **Emparejar una plataforma de bajo consumo con una fuente sobredimensionada.** Una CPU de 6 W detrás de una fuente ATX de 750 W puede ser menos eficiente en reposo que la misma placa detrás de una SFX de 250 W, porque el pico de eficiencia está muy por debajo de la carga máxima.
5. **Comprar más puertos SATA de los que la caja tiene bahías.** Seis puertos en una caja de 4 bahías es dinero tirado; ocho puertos en una caja de 6 bahías solo cuentan como previsión si la caja puede ampliarse de verdad.
6. **Pasar por alto la gestión fuera de banda.** En cualquier despliegue sin pantalla —un cuarto de almacenamiento en un despacho, un laboratorio en un rack de colocación— vPro o IPMI ahorran una visita cada vez que un gestor de arranque falla.
7. **Comprar una placa con memoria soldada sin calcular antes la necesidad de memoria.** La memoria soldada es definitiva en el momento del pedido, así que la carga máxima debe calcularse por adelantado.

## IX. Preguntas frecuentes

### ¿Necesita memoria ECC un NAS doméstico?

Para fotos y multimedia domésticos, ECC es un extra y no un requisito: 32 GB de DDR4 sin ECC son totalmente suficientes. ECC se vuelve importante cuando los datos no se pueden recrear o cuando la corrupción silenciosa tiene consecuencias legales o financieras, y por eso los despachos jurídicos y las asesorías deben tratarlo como requisito obligatorio.

### ¿Cuántos contenedores Docker o transcodificaciones 4K soporta una CPU integrada de bajo consumo?

Un chip de cuatro núcleos de bajo consumo ejecuta cómodamente una docena de contenedores ligeros más Plex o Jellyfin, porque la transcodificación la hace la GPU integrada y no la CPU. Con 4K HEVC, cuenta con 1–2 transcodificaciones por hardware simultáneas; por encima de eso necesitas una plataforma multinúcleo o una GPU dedicada. Normalmente la memoria llega a su límite antes que la CPU: 32 GB es el techo práctico de esta clase de plataforma.

### ¿Basta 2,5GbE para editar o es obligatorio 10GbE?

2,5GbE mide unos 280 MB/s en la práctica, suficiente para edición 1080p de un solo flujo y flujos 4K basados en proxies. La edición online en 4K o 8K nativo y varias estaciones de trabajo simultáneas requieren 10GbE: o una placa con doble 10GbE nativo, o una aproximación de agregación con cuatro puertos 2,5GbE.

### ¿Por qué un despacho pequeño no compra simplemente un NAS de marca?

Un NAS de marca es una opción razonable cuando el despacho no tiene personal de TI ni expectativas de crecimiento. Montarlo tú resulta atractivo cuando necesitas memoria ECC a un precio concreto, quieres controlar el sistema operativo y la política de instantáneas, o prevés que el archivo supere un equipo de bahías fijas. La contrapartida es que la integración y el soporte pasan a ser tu responsabilidad.

### ¿Cómo se amplía una placa Mini-ITX con solo seis puertos SATA a diez discos?

Por la ranura PCIe. Una ranura PCIe 3.0 x4 de extremo abierto acepta una tarjeta controladora SATA, o un adaptador M.2 a SATA puede derivar la ranura M.2. Si el sistema destino es TrueNAS u otro sistema ZFS, asegúrate de que la tarjeta de expansión funciona en modo IT o AHCI y no en modo RAID por hardware.

### ¿Bastan 32 GB de memoria soldada?

Para una biblioteca multimedia, una docena de contenedores e inferencia de IA local con modelos pequeños, 32 GB de memoria de alta frecuencia son suficientes y notablemente más rápidos que DDR4 en ranuras. Se convierte en limitación si planeas ejecutar varias VM grandes o si el working set de tu pool ZFS supera unos 20 GB. En ese caso, una plataforma con ranuras y techo de 128 GB es la opción más segura a largo plazo.

### ¿Requiere una GPU dedicada la transcodificación de Plex o Jellyfin?

No. Las generaciones recientes de gráficos integrados de Intel soportan transcodificación por hardware mediante Quick Sync. Una GPU dedicada solo merece la pena para un número elevado de flujos 4K simultáneos o cuando las cargas de IA superan lo que puede ofrecer la NPU.

### ¿Puede una placa de consumo funcionar 24/7 en un homelab?

Sí, siempre que el diseño de refrigeración sea adecuado. Una plataforma de TDP bajo con curvas de ventilador configurables está pensada para funcionar de forma continua en una caja pequeña. Los riesgos reales son la acumulación de polvo, un flujo de aire insuficiente donde se apilan los discos y una fuente de alimentación infradimensionada, no la plataforma en sí.

## X. Conclusión: fija el escenario y luego tres cifras

No existe una placa base para NAS universalmente óptima, solo una placa que encaja con una carga de trabajo concreta. Cuando dejas de mirar tablas de especificaciones y partes del despliegue, el proceso de selección se acorta: fija el escenario y luego tres cifras —cuántas bahías necesitas ahora y dentro de tres años, cuánto ancho de banda de red consume realmente tu carga y qué techo de memoria requieren tu sistema y tus servicios—. Todo lo demás es detalle.

| Si tu requisito principal es…                      | Requisitos clave de especificación                                                               |
|----------------------------------------------------|--------------------------------------------------------------------------------------------------|
| El menor consumo en reposo para uso doméstico 24/7 | Potencia de CPU ≤10 W, 6 SATA nativos, doble 2,5GbE, techo de 32 GB                              |
| Inferencia de IA local sin dependencia de la nube  | NPU integrada o ranura PCIe x8, 32–64 GB de memoria de alta frecuencia, 2–4 NVMe, 2,5GbE inicial |
| Integridad de datos y gestión remota               | Chipset de servidor con ECC, vPro o IPMI, 8 SATA + 3 NVMe                                        |
| Densidad de núcleos por vatio para virtualización  | 6 núcleos / 12 hilos a 15 W, cuatro 2,5GbE, techo de 64 GB                                       |
| Techo de memoria y flexibilidad de expansión       | 128 GB DDR4, 8 SATA + 4 NVMe, tres ranuras PCIe                                                  |

**Siguiente paso:** toma esas tres cifras y filtra placas base con ellas: descarta primero por número de bahías, luego por techo de memoria y después por red y expansión. Si el plan de redundancia aún no está decidido, lee la [guía completa de RAID para NAS](https://www.nasboost.com/es/the-complete-nas-raid-guide-secure-your-data-performance-2026/) antes de fijar el número de bahías.
