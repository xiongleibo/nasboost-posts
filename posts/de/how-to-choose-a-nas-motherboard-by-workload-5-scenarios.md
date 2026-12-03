---
title: "NAS-Mainboard nach Workload auswählen (5 Szenarien)"
lang: "de"
slug: "how-to-choose-a-nas-motherboard-by-workload-5-scenarios"
canonical_url: "https://www.nasboost.com/de/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/"
---

## I. Warum das Mainboard zuerst kommt

**Kurzfassung:** Beim NAS-Bau ist das Mainboard die einzige Komponente, die sich später nicht einzeln aufrüsten lässt. Es legt in einem Zug die Obergrenzen der gesamten Maschine fest — wie viele Laufwerke Sie anschließen können, wie schnell das Netzwerk laufen kann, wie viel Arbeitsspeicher Sie jemals einbauen können und wie viel Strom das System im Leerlauf zieht. Das falsche Mainboard ist kein Aufrüstproblem, sondern ein Neubauproblem. Deshalb beginnt dieser Leitfaden beim Mainboard und ordnet ihm anschließend fünf reale Workloads zu.

### 1.1 Das Mainboard ist die einzige unumkehrbare Entscheidung

Jedes andere Teil eines NAS lässt sich tauschen. Eine ausgefallene Festplatte wird ersetzt. Ein Gehäuse, das sich als zu klein erweist, wird gegen ein größeres getauscht. Die CPU sitzt in einem Sockel. Das Betriebssystem liegt auf einem Datenträger und lässt sich neu installieren. Selbst das Netzteil ist ein Standardteil, das man an einem Nachmittag aufrüsten kann.

Das Mainboard ist anders. Sobald ein System um eine bestimmte Platine herum aufgebaut ist, sind fünf Obergrenzen festgenagelt:

| Festgelegte Obergrenze              | Was das konkret bedeutet                                                                                                                                                          |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Laufwerksplätze**                 | Die nativen SATA-Ports bestimmen, wie viele Laufwerke Sie ohne Erweiterungskarte anschließen können. Sechs Ports bedeuten sechs Plätze — es sei denn, Sie opfern einen PCIe-Slot. |
| **Netzwerkbandbreite**              | Onboard-NICs sind fest verlötet. Eine Platine mit nur 2,5GbE wird keine 10GbE-Platine — Sie können nur eine Karte ergänzen, wenn noch ein Slot und Lanes frei sind.               |
| **Erweiterungs-Lanes**              | PCIe-Lanes müssen zwischen M.2, SATA-Controllern und NICs aufgeteilt werden. Geben Sie alle an NVMe, bleibt für einen HBA womöglich keine übrig.                                  |
| **Speicherobergrenze**              | Anzahl der DIMM-Slots und die maximale Kapazität des Chipsatzes bestimmen den Gesamtspeicher. Verlöteter Speicher ist dauerhaft auf den Werkswert fixiert.                        |
| **Leerlaufleistung und Formfaktor** | Die CPU-Plattform und die Platinenabmessungen legen die Untergrenze Ihrer Stromrechnung fest und bestimmen, welche Gehäuse physisch passen.                                       |

Eine dieser Grenzen später zu verschieben bedeutet, das Mainboard zu wechseln — und ein Mainboard-Wechsel zieht in der Regel CPU und Speicher mit sich, manchmal auch das Gehäuse. In der Praxis ist das falsche Mainboard kein Aufrüstpfad, sondern ein Neubau.

### 1.2 Was passiert, wenn das Mainboard zuletzt gewählt wird

Der häufigste Fehler ist nicht der Kauf einer schlechten Platine. Es ist der Kauf einer guten Platine in der falschen Reihenfolge. Drei Muster wiederholen sich ständig:

- **Die Platzfalle.** Sie kaufen zuerst ein 8-Bay-Gehäuse und wählen dann eine Mini-ITX-Platine mit nur sechs SATA-Ports, weil sie den geringsten Leerlaufverbrauch hat. Zwei Plätze bleiben leer, bis Sie eine Erweiterungskarte kaufen — und der einzige freie Slot ist der M.2, den Sie bereits für den Cache reserviert hatten.
- **Die Bandbreitenfalle.** Sie wählen eine Platine, weil ihre CPU in Benchmarks gut abschneidet, und stellen dann fest, dass sie nur einen einzigen 2,5GbE-Port hat. Zwei Cutter können nicht gleichzeitig 4K-Timelines über eine 2,5GbE-Verbindung ziehen, also brauchen Sie eine 10GbE-Karte — doch der verbleibende PCIe-Slot ist x1.
- **Die Speicherfalle.** Eine kompakte Platine mit 32GB verlötetem Speicher wirkt für einen Medienserver perfekt. Zwei Jahre später soll die Maschine auch ein paar VMs betreiben, und 32GB werden zur Wand, die sich mit keinem Geld mehr überwinden lässt.

Alle drei Fälle haben dieselbe Ursache: Die Mainboard-Entscheidung fiel, bevor der Workload verstanden war. Eine Korrektur im Nachhinein ist jedes Mal teuer.

### 1.3 Die richtige Reihenfolge: Workload → Einschränkungen → Parameter → Mainboard

Die hier verwendete Methode ist bewusst das Gegenteil eines direkten Datenblatt-Vergleichs:

1. **Workload benennen.** Nicht „ein NAS“, sondern „ein Plex-Server plus Foto-Backup für eine vierköpfige Familie“ oder „ein 4K-Schnitt-Array, das zwei Workstations teilen“.
2. **Harte Einschränkungen ableiten.** Aus dem Workload vier nicht verhandelbare Zahlen gewinnen: benötigte Plätze jetzt und in drei Jahren, dauerhafter Netzwerkdurchsatz, Speicherobergrenze und ob ECC zwingend ist.
3. **Parameter priorisieren.** Einschränkungen sind nicht gleichwertig. In einer Kanzlei schlägt ECC alles; im Heimkino steht der Leerlaufverbrauch an erster Stelle. Die Rangfolge entscheidet, welche Spezifikation Sie zuerst ansehen.
4. **Platinen filtern.** Sind die Einschränkungen fixiert und die Prioritäten gerankt, qualifizieren sich nur noch eine Handvoll Platinen — und die verbleibende Wahl wird zu einer Frage von Budget und Bauaufwand statt von Rätselraten.

Die Abschnitte II bis VI wenden diese Methode auf fünf konkrete Szenarien an. Jedes folgt derselben Struktur: reale Anforderungen → Parameterpriorität → quantifizierte Schwellenwerte → Auswahl-Checkliste → wer dieses Szenario nicht wählen sollte.

### 1.4 Wo RAID hineinpasst

Eine Abhängigkeit steht vor dem Mainboard: das RAID-Level. Die RAID-Wahl bestimmt die nutzbare Kapazität, die nutzbare Kapazität bestimmt die Anzahl der benötigten Laufwerke, und die Laufwerksanzahl ist der erste Filter bei der Mainboard-Auswahl. Wenn das RAID-Level noch nicht feststeht, lesen Sie zuerst unseren [kompletten NAS-RAID-Leitfaden](https://www.nasboost.com/de/the-complete-nas-raid-guide-secure-your-data-performance-2026/) und kommen Sie mit einer Laufwerksanzahl zurück.

### 1.5 Fünf Szenarien auf einen Blick

Die folgende Tabelle ist eine komprimierte Fassung der Abschnitte II bis VI. Finden Sie Ihre Zeile und lesen Sie dann den passenden Abschnitt für die Begründung und die exakten Schwellenwerte.

| Szenario                                      | Plätze | Entscheidende Parameter                                          | Plattformtyp                               |
|-----------------------------------------------|--------|------------------------------------------------------------------|--------------------------------------------|
| **1. Heimkino und Foto-Backup**               | 4–6    | Leerlaufleistung, Hardware-Transcoding, dual 2,5GbE              | Stromsparende Embedded-Plattform           |
| **2. Videoschnitt und Produktion**            | 8–12   | 10GbE-Bandbreite, Speicherobergrenze, NVMe-Lanes                 | Leistungsstarke Consumer-/Mobile-Plattform |
| **3. Kanzleien, Steuerbüros, kleine Studios** | 6–8    | ECC-Speicher, Out-of-Band-Management, 24/7-Stabilität            | Server-Chipsatz-Plattform                  |
| **4. Homelab und Virtualisierung**            | 6+     | Kerne und Threads, Speicherkapazität, Anzahl NICs                | Vielkernige Stromspar-/Consumer-Plattform  |
| **5. Lokale KI**                              | 4–8    | NPU- oder GPU-Beschleunigung, Speicherbandbreite, PCIe-4.0-Lanes | Neuere Plattform mit NPU                   |

### 1.6 Was, wenn Sie mehrere Szenarien gleichzeitig treffen

Reale Installationen sind meist Hybriden — Plex und ein Homelab gleichzeitig, oder Videoschnitt während der Archivierung von Mandantenverträgen. Mitteln Sie die Anforderungen nicht. **Ranken Sie sie.** Das Szenario mit den höchsten Fehlerkosten hat Vorrang, der Rest wird zu „sekundären Einschränkungen, die nicht verletzt werden dürfen“ herabgestuft.

- **Datenintegrität schlägt Performance.** Wenn ein Teil des Workloads aus Aufzeichnungen besteht, die nicht wiederherstellbar sind, wird ECC zum harten Filter — selbst wenn die Hauptnutzung Media-Streaming ist.
- **Bandbreite schlägt Kernanzahl.** Wenn zwei Cutter gleichzeitig auf das Array zugreifen, ist 10GbE nicht verhandelbar, selbst wenn die Maschine auch Container betreibt.
- **Langfristig schlägt die Speicherobergrenze alles.** Eine Platine, die niemals über 32GB hinauskommt, wird irgendwann ersetzt — egal wie gut sie heute passt.

## II. Szenario 1: Heimkino und Foto-Backup

### Heimkino-NAS: reale Anforderungen

Ein Heim-NAS läuft 24/7, meist im Wohnzimmer oder Arbeitszimmer, und der Nutzer erwartet, es nie zu hören. Strom zählt genau deshalb, weil die Maschine nie schläft. Die Last ist stoßweise: Plex oder Jellyfin transcodiert abends einen 4K-Stream, Handys laden nachts automatisch Fotos hoch, und dazwischen laufen einige Docker-Container — Home Assistant, qBittorrent, Immich. Niemand will während eines Films einen Serverlüfter hören.

Die Platzanzahl wird meist von der Fotobibliothek bestimmt, nicht von Filmen. Eine vierköpfige Familie erzeugt 30–60GB Fotos und Videos pro Jahr; über ein Jahrzehnt mit Snapshots und einer zweiten Kopie gehalten, landet man bequem im Bereich von 4–6 Plätzen. Mehr ist meist ein Zeichen dafür, dass die Maschine still zu einem Homelab wird — das ist Szenario 4.

### Heimkino-NAS: Parameterpriorität

**Leerlaufleistung &gt; Transcoding-Fähigkeit &gt; Plätze &gt; Netzwerkgeschwindigkeit.** Eine Platine mit 6W-CPU-Package bringt das Gesamtsystem auf 15–20W im Leerlauf, was sich direkt auf der Stromrechnung zeigt und lüfterlose oder nahezu lautlose Builds ermöglicht. Transcoding kommt an zweiter Stelle, weil 4K HEVC heute das Standardformat ist und ein stromsparender Chip beim Software-Transcoding unweigerlich ruckelt.

### Heimkino-NAS: Parameter-Schwellenwerte

- CPU-Package-Leistung: **≤ 10W** (6W ist besser) für 24/7-Betrieb
- Leerlaufleistung des Gesamtsystems: **≤ 25W** inklusive heruntergefahrener Laufwerke
- Hardware-Transcoding: **Intel Quick Sync erforderlich**, 1–2 gleichzeitige 4K-HEVC-Streams
- Native SATA: **4–6 Ports**, exakt passend zu den Gehäuseplätzen
- Netzwerk: **dual 2,5GbE** — einer für das LAN, einer für Link Aggregation oder einen virtuellen Router
- Speicher: **mindestens 16GB, Obergrenze 32GB** reicht für Plex, Immich und ein Dutzend Container

### Heimkino-NAS: Auswahl-Checkliste

- Prüfen, ob die CPU eine integrierte Grafik mit Quick-Sync-Unterstützung hat (Modelle ohne iGPU können nicht hardware-transcodieren)
- Prüfen, ob die Anzahl der SATA-Ports zu den Gehäuseplätzen passt — nicht mehr, nicht weniger
- Prüfen, ob der NIC ein ausgereifter Baustein wie der Intel i226-V ist und kein No-Name-2,5GbE-Controller
- Prüfen, ob der Speicher gesteckt und nicht verlötet ist, damit später Erweiterungsraum bleibt
- Prüfen, ob mindestens ein PCIe-Slot für eine künftige 10GbE-NIC oder einen SATA-Controller frei bleibt
- Prüfen, ob der Formfaktor (Mini-ITX) in das vorgesehene Gehäuse passt

**Wer das nicht wählen sollte:** Sie planen mehrere VMs, brauchen ECC-Speicher oder wissen bereits, dass Sie acht Laufwerke überschreiten werden. Wechseln Sie zu den Standards aus Szenario 3 oder Szenario 4.

Wenn Sie einen Ausgangspunkt möchten, der diese Schwellenwerte bereits erfüllt, sehen Sie sich das [NasBoost M13-N](https://www.nasboost.com/de/product/nasboost-m13-n-nas-motherboard-itx/) an.

## III. Szenario 2: Videoschnitt und Produktion

### Videoschnitt-NAS: reale Anforderungen

Ein geteiltes Schnitt-Array wird an einer Sache gemessen: ob eine 4K-Timeline beim Scrubben Frames verliert. Das bedeutet dauerhaften sequenziellen Durchsatz weit über das hinaus, was 2,5GbE liefern kann, genug Speicher, damit der ZFS-ARC Metadaten-Lookups abfangen kann, und genug NVMe-Kapazität für Proxies und Cache. Mehrere Workstations greifen meist gleichzeitig auf das Array zu, daher zählen aggregierte Bandbreite und Portanzahl mehr als Single-Stream-Geschwindigkeit. Thunderbolt-Direktanschluss ist ein Bonus für Mac- oder PC-Workstation-Workflows.

Die Platzanzahl wird hier vom Working Set plus Projektarchiv bestimmt. Ein Zwei-Cutter-Betrieb, der 4K mit 400Mbps dreht, erzeugt rund 180GB pro Stunde Material; ein einzelnes Projekt kann ein Terabyte verbrauchen, bevor es ausgeliefert ist. Acht Plätze in RAID-Z2 lassen sechs Laufwerke nutzbarer Kapazität — das praktische Minimum für einen Arbeitspool plus eine Archivstufe.

### Videoschnitt-NAS: Parameterpriorität

**Netzwerkbandbreite &gt; Speicherobergrenze &gt; NVMe-Lanes &gt; CPU.** Eine starke CPU hinter einem 2,5GbE-Port ist der Flaschenhals; eine gewöhnliche CPU hinter dual 10GbE ist es nicht.

### Videoschnitt-NAS: Parameter-Schwellenwerte

- Netzwerk: **10GbE erforderlich** (nativ oder dual 10GbE); 2,5GbE endet in der Praxis bei etwa 280MB/s
- Speicher: **mindestens 64GB, 128GB empfohlen** für ZFS-ARC bei einem großen Media-Pool
- NVMe: **2–4 PCIe-4.0-x4-Slots** für Proxy- und Cache-Volumes
- Native SATA: **8–12 Ports** für Arbeitspool plus Projektarchiv
- PCIe-Erweiterung: **mindestens ein x8-Slot noch frei**, nachdem Storage und Netzwerk zugeteilt sind
- Optional: **Thunderbolt 4** für direkt angeschlossene Schnitt-Workstations

### Videoschnitt-NAS: Auswahl-Checkliste

- Prüfen, ob 10GbE nativ ist oder einen PCIe-Slot belegt — beides hat sehr unterschiedliche Lane-Budgets
- Prüfen, ob der Speicher gesteckt ist und eine Obergrenze von mindestens 64GB hat; bei verlötetem Speicher muss der Spitzenbedarf vorher berechnet werden
- Prüfen, ob die M.2-Slots PCIe x4 statt x1 sind, sonst erreichen NVMe-Laufwerke ihre Nenngeschwindigkeit nicht
- Prüfen, ob die Anzahl der SATA-Ports zu den Gehäuseplätzen passt und ein Slot für HBA-Erweiterung frei bleibt
- Prüfen, ob die physische Länge und die Signallane-Anzahl jedes PCIe-Slots stimmen (ein x16-Slot kann nur x8 Lanes führen)
- Prüfen, ob der Formfaktor ins Gehäuse passt (eine MATX-Platine geht nicht in ein ITX-Gehäuse)

### Wie Sie über acht Plätze hinaus erweitern

Wenn das Projektarchiv die nativen Ports übersteigt, erweitern Sie über einen PCIe-Slot statt durch Plattformwechsel. Drei Dinge zählen bei der Kartenwahl:

- **Nutzen Sie einen HBA im IT- oder AHCI-Modus**, keine Hardware-RAID-Karte. ZFS braucht direkten Laufwerkszugriff, um Redundanz und Prüfsummen selbst zu verwalten, und Hardware-RAID blockiert diese Ebene.
- **Rechnen Sie die Lane-Kosten.** Ein 8-Port-HBA braucht typischerweise PCIe 3.0 x8; führt der Slot nur x4 Lanes, wird die Bandbreite zum Flaschenhals.
- **Bevorzugen Sie SFF-8643 oder SFF-8087 auf 4× SATA Breakout-Kabel** — sie lassen sich in einem dichten Gehäuse weit besser verlegen als einzelne SATA-Kabel.

**Wer das nicht wählen sollte:** Der Workload ist 1080p-Schnitt an einer einzigen Workstation ohne gleichzeitigen Zugriff — eine 2,5GbE-Plattform und eine kleinere Platzanzahl sparen Geld, ohne den Workflow zu beeinträchtigen.

Wenn Sie einen Ausgangspunkt möchten, der diese Schwellenwerte bereits erfüllt, sehen Sie sich das [NasBoost H670-N](https://www.nasboost.com/de/product/nasboost-h670-n-nas-motherboard-itx/) an.

## IV. Szenario 3: Kanzleien, Steuerbüros und kleine Studios

### Kanzlei- und Steuerbüro-NAS: reale Anforderungen

In einer Kanzlei oder Steuerpraxis enthält das NAS Dateien, die nicht wiederherstellbar sind: unterzeichnete Verträge, Fallakten, Mandantenkonten und Korrespondenz, die Jahre später noch vorgelegt werden muss. Das Bedrohungsmodell unterscheidet sich völlig von einem Heimserver. Performance ist irrelevant; **stille Datenkorruption** ist der Feind. Ein Laufwerk, das fehlerhafte Daten zurückgibt, ohne einen Fehler zu melden, kann einen gescannten Vertrag still zerstören, und keine RAID-Redundanz fängt das ab. Diese Maschinen stehen meist unbeaufsichtigt in einem Lagerraum, daher ist Fernverwaltung kein Luxus — sie ist der Grund, warum Sie nicht ins Büro fahren müssen, um einen Einschaltknopf zu drücken.

Die Platzanzahl ist bescheiden, weil die Daten Text und Scans sind, kein Video. Sechs bis acht Plätze in RAID-Z2 oder SHR-2 decken jahrelanges Wachstum für eine Praxis mit fünf bis zwanzig Personen ab, mit Raum für Snapshots.

### Kanzlei- und Steuerbüro-NAS: Parameterpriorität

**ECC-Speicher &gt; Out-of-Band-Fernverwaltung &gt; 24/7-Stabilität &gt; Plätze &gt; Performance.** ECC ist die einzige gängige Verteidigung gegen stille Korruption auf Speicherebene, und ZFS-End-to-End-Prüfsummen entfalten ihren vollen Wert nur, wenn der Speicherpfad geschützt ist.

### Kanzlei- und Steuerbüro-NAS: Parameter-Schwellenwerte

- Speicher: **echtes ECC-DDR4 erforderlich** — CPU, Chipsatz und DIMM müssen alle unterstützen
- Speicherkapazität: **mindestens 32 GB, empfohlen 64 GB**
- Out-of-Band-Verwaltung: **vPro oder IPMI erforderlich** für Headless-Wiederherstellung
- Native SATA: **6–8 Ports**, dazu **2–3 NVMe** für gespiegeltes Boot-Laufwerk und Cache
- Stromversorgung: **Standard-24-Pin-ATX**, damit ein zuverlässiges Server-Netzteil beschaffbar bleibt
- Verfügbarkeitsziel: **24/7 mit USV und geordnetem Herunterfahren** — ein unsauberes Abschalten ist die häufigste Ursache für Pool-Korruption

### Kanzlei- und Steuerbüro-NAS: Auswahl-Checkliste

- Prüfen, ob die CPU ECC unterstützt (nicht jede CPU einer Generation tut das — offizielles Datenblatt kontrollieren)
- Prüfen, ob der Chipsatz ECC unterstützt, nicht nur ob das Board ECC-DIMM-Slots hat
- Prüfen, ob die DIMMs selbst ECC-UDIMM oder RDIMM sind und zur Board-Spezifikation passen
- Prüfen, ob die Out-of-Band-Verwaltung vPro oder IPMI ist — Konfiguration und Kosten unterscheiden sich
- Prüfen, ob der Stromanschluss Standard-24-Pin ist, um ein proprietäres Netzteil zu vermeiden
- Prüfen, ob das Board automatisches Einschalten nach Stromausfall unterstützt (eine BIOS-Option)

### Der Compliance-Aspekt

ECC-Speicher schützt vor stiller Korruption, Snapshots schützen vor versehentlichem Löschen und Ransomware, und Offsite-Replikation deckt Feuer, Diebstahl und Überschwemmung ab. Zusammen bilden die drei Ebenen eine prüfbare Schutzkette, die eine Kanzlei ihren Mandanten und Versicherern vorlegen kann. Bei der Mainboard-Auswahl ist die ECC-Unterstützung das erste Glied dieser Kette und darf nicht übersprungen werden.

**Wer das nicht wählen sollte:** Der Workload ist überwiegend KI-Inferenz oder schwere Virtualisierung, wo die älteren CPU-Generationen typischer Server-Chipsatz-Plattformen zum Flaschenhals werden.

Wenn Sie einen Ausgangspunkt möchten, der diese Schwellenwerte bereits erfüllt, sehen Sie sich das [NasBoost C246-N](https://www.nasboost.com/de/product/nasboost-c246-n-nas-motherboard-itx/) an.

## V. Szenario 4: Homelab — Virtualisierung, virtueller Router, Container

### Homelab-NAS: reale Anforderungen

Ein Homelab-Mainboard muss mehrere Proxmox-VE-VMs, ein Dutzend Docker-Container und oft gleichzeitig einen virtuellen Router tragen. Jede VM braucht eigenen Speicher, jedes Netzsegment braucht einen physischen oder VLAN-getaggten Port, und der gesamte Stack muss nach einem Neustart ohne manuellen Eingriff wieder hochkommen. Kern- und Thread-Anzahl bestimmen, wie viele Dienste gleichzeitig ohne Konkurrenz laufen können; die Speicherkapazität bestimmt, wie viele VMs hineinpassen.

In diesem Szenario schmerzt die Speicherobergrenze am stärksten. Ein Lab wächst erfahrungsgemäß: Die VM, die zum Testen dazukam, wird produktiv, und der Container, der für ein Experiment gestartet wurde, wird zu etwas, von dem der Haushalt abhängt.

### Homelab-NAS: Parameterpriorität

**Kern- und Thread-Anzahl &gt; Speicherkapazität &gt; NIC-Anzahl &gt; PCIe-Erweiterung.** Unter dieser Last schlägt sechs Kerne mit 64 GB durchgängig acht Kerne mit 16 GB.

### Homelab-NAS: Parameter-Schwellenwerte

- CPU: **mindestens 6 Kerne / 12 Threads**, um VM- und Container-Dichte zu tragen
- Speicher: **mindestens 64 GB**, grob geschätzt 8 GB pro VM plus 8 GB für den Hypervisor
- Netzwerk: **4 × 2,5GbE**, um WAN, LAN, DMZ und Management auf unabhängige physische Ports zu trennen
- Speichermedien: **6+ SATA** plus **2 NVMe** — eine für den Hypervisor, eine für VM-Storage
- Kühlung: **konfigurierbare Lüfterkurven erforderlich**, wenn eine 15-W-CPU und sechs Laufwerke ein kleines Gehäuse teilen
- ECC: optional, außer das Lab speichert auch die in Szenario 3 beschriebenen Daten

### Homelab-NAS: Auswahl-Checkliste

- Prüfen, ob die CPU-Anzahl physische Kerne meint oder Hyperthreading einschließt — die VM-Dichte hängt an logischen Threads
- Prüfen Sie DIMM-Slot-Anzahl und maximale Kapazität pro Modul, um die reale Obergrenze zu berechnen
- Prüfen, ob die NICs unabhängige Controller sind oder einen Switch-Chip teilen — Letzteres beeinträchtigt die Leistung des virtuellen Routers
- Prüfen Sie die VT-d- / AMD-Vi-Unterstützung (erforderlich für PCIe-Passthrough)
- Prüfen, ob das BIOS eigene Lüfterkurven erlaubt — die Kühlung im kleinen Gehäuse hängt davon ab
- Prüfen, ob genügend M.2-Slots vorhanden sind, um Boot-Laufwerk und VM-Storage zu trennen

**Wer das nicht wählen sollte:** Compliance-Anforderungen schreiben ECC vor — die meisten Consumer-Plattformen unterstützen es nicht. Wechseln Sie zu den Standards aus Szenario 3.

Wenn Sie einen Ausgangspunkt möchten, der diese Schwellenwerte bereits erfüllt, sehen Sie sich das [NasBoost M15-N](https://www.nasboost.com/de/product/nasboost-m15-n-nas-motherboard-itx/) an.

## VI. Szenario 5: Lokale KI

### Lokale-KI-NAS: reale Anforderungen

Inferenz lokal ausführen, statt Daten in die Cloud zu schicken: Chat mit kleinen Sprachmodellen, automatisches Tagging von Fotos und Dokumenten, Objekterkennung, Spracherkennung und ein lokaler Inferenz-Endpunkt für andere Dienste im Homelab. Das bestimmende Merkmal dieser Last ist **stoßartiger Rechenbedarf plus dauerhafte Speicherresidenz** — während der Inferenz ist CPU oder Beschleuniger gesättigt, und im Leerlauf belegen die Modellgewichte weiterhin Speicher. Sie konkurriert um dieselben Ressourcen wie die Speicherdienste, weshalb erzwungene CPU-Inferenz sowohl das Array als auch die Netzwerkdienste ausbremst.

Die Platzanzahl ist niedrig, weil der Kapazitätsdruck von Modellen und Datensätzen kommt, nicht von einem großen Kaltarchiv. Einige Terabyte NVMe plus ein bescheidener HDD-Pool decken die meisten Heim- und Kleinbüro-Setups ab.

### Lokale-KI-NAS: Parameterpriorität

**KI-Beschleunigungsfähigkeit &gt; Speicherbandbreite und -kapazität &gt; PCIe-Lanes &gt; Netzwerkbandbreite.** Die Inferenzgeschwindigkeit hängt vom Durchsatz des Beschleunigers und der Speicherbandbreite ab, nicht von der Platzanzahl; das Netzwerk wird erst zum Flaschenhals, wenn Datensätze oder Modelle von einem anderen Rechner gezogen werden.

### Lokale-KI-NAS: Parameter-Schwellenwerte

- KI-Beschleunigung: **eine integrierte NPU oder ein freier PCIe-Slot mit x8 oder besser** für eine dedizierte GPU; ohne beides fällt die Inferenz auf die CPU zurück und läuft eine Größenordnung langsamer
- Speicher: **mindestens 32 GB bei hoher Frequenz** — Ladezeit des Modells und Inferenzlatenz folgen direkt der Speicherbandbreite; für Modelle über 7B Parameter sind 64 GB ratsam
- Speicherobergrenze: Ist der Speicher verlötet, dimensionieren Sie ihn vor dem Kauf für das größte Modell, das Sie je fahren werden — später lässt sich das nicht korrigieren
- PCIe: **PCIe-4.0-Lanes** für NVMe mit Modellen und Datensätzen, plus Reserve für eine GPU
- Speichermedien: **4–8 SATA-Ports** genügen; der Kapazitätsdruck bei lokaler KI kommt von Modellen und Datensätzen, nicht von Massen-Kaltdaten
- Netzwerk: **2,5GbE zum Start**, Umstieg auf 10GbE erst, wenn Modelle oder Datensätze zwischen Rechnern geteilt werden

### Lokale-KI-NAS: Auswahl-Checkliste

- Prüfen Sie die Recheneinheiten (TOPS) der NPU und die unterstützten Frameworks — die Hersteller-Ökosysteme unterscheiden sich stark
- Prüfen, ob das Ziel-Framework (llama.cpp, ONNX Runtime, OpenVINO) diesen Beschleuniger tatsächlich unterstützt; Papier-Durchsatz ist kein nutzbarer Durchsatz
- Prüfen, ob der Speicher verlötet oder gesteckt ist — verlöteter Speicher muss vorab für das größte Modell dimensioniert werden
- Prüfen Sie Lane-Anzahl und Generation des PCIe-Slots; eine dedizierte GPU braucht meist x8 oder besser
- Prüfen Sie die Anzahl der NVMe-Slots — Modelle und Datensätze auf rotierenden Platten verlangsamen das Laden spürbar
- Prüfen, ob die Kühlung lange, kontinuierliche Inferenzlasten tragen kann

**Wer das nicht wählen sollte:** Die KI-Last braucht mehr als 32 GB Speicher oder eine vollwertige Datacenter-GPU — dann folgen Sie den Hoch-Erweiterungs-Standards aus Szenario 2 und planen Sie eine dedizierte GPU ein.

## VII. Parametervergleich über alle Szenarien

### 7.1 Fünf Szenarien im direkten Vergleich

| Parameter              | 1\. Heimkino                    | 2\. Videoschnitt        | 3\. Kanzlei / Steuerbüro | 4\. Homelab              | 5\. Lokale KI          |
|------------------------|---------------------------------|-------------------------|--------------------------|--------------------------|------------------------|
| Plätze                 | 4–6                             | 8–12                    | 6–8                      | 6+                       | 4–8                    |
| CPU-Klasse             | Stromsparend eingebettet, ≤10 W | Hochleistungs-Multicore | Server-Grade mit ECC     | Vielkernig, stromsparend | Mit NPU oder GPU-fähig |
| Speicherobergrenze     | 32 GB                           | 64–128 GB               | 64 GB ECC                | 64–128 GB                | 32–64 GB               |
| ECC                    | Nicht nötig                     | Nicht nötig             | **Erforderlich**         | Optional                 | Nicht nötig            |
| Netzwerk               | Dual 2,5GbE                     | **10GbE**               | 3 × 2,5GbE               | 4 × 2,5GbE               | 2,5GbE zum Start       |
| NVMe                   | 2                               | 2–4                     | 3                        | 2                        | 2–4                    |
| Out-of-Band-Verwaltung | Keine                           | Keine                   | **vPro / IPMI**          | Keine                    | Keine                  |
| Leerlauf-Leistungsziel | ≤25 W                           | Unkritisch              | Unkritisch               | ≤35 W                    | Unkritisch             |

### 7.2 Wie bei Parameterkonflikten entschieden wird

Wenn zwei Szenarien die Parameter in entgegengesetzte Richtungen ziehen, entscheiden Sie in dieser Reihenfolge:

1. **ECC zuerst.** Wenn Daten nicht wiederherstellbar sind, ist ECC ein harter Filter, und alles andere richtet sich danach.
2. **Speicherobergrenze zweitens.** Eine verlötete oder gedeckelte Speicherkonfiguration lässt sich später nicht beheben; Bandbreite und CPU haben noch Workarounds.
3. **Netzwerk drittens.** 10GbE lässt sich manchmal mit einer PCIe-NIC nachrüsten — aber nur, wenn ein Slot und Lanes frei bleiben.
4. **Leistung und Formfaktor zuletzt.** Diese beeinflussen Kosten und Geräusch, nicht die Fähigkeiten.

## VIII. Typische Fehler in allen Szenarien

1. **SATA-Ports zählen, ohne PCIe-Lanes zu zählen.** Ein M.2-auf-SATA-Adapter verbraucht Lanes, die eine 10GbE-NIC braucht. Berechnen Sie das gesamte Lane-Budget, bevor Sie eine Erweiterungskarte kaufen.
2. **Annehmen, ein ECC-Slot bedeute ECC-Unterstützung.** ECC erfordert, dass CPU, Chipsatz und DIMM alle unterstützen — keines der drei darf fehlen.
3. **Das NIC-Modell ignorieren.** Der Intel i226-V wird wegen seiner Stabilität unter Dauerlast gewählt; No-Name-2,5GbE-Controller sind eine häufige Ursache für Link-Abbrüche und Treiberprobleme auf Linux-basierten NAS-Systemen.
4. **Eine stromsparende Plattform mit einem überdimensionierten Netzteil paaren.** Eine 6-W-CPU hinter einem 750-W-ATX-Netzteil kann im Leerlauf ineffizienter sein als dasselbe Board hinter einem 250-W-SFX-Netzteil, weil der Effizienzgipfel weit unter Volllast liegt.
5. **Mehr SATA-Ports kaufen, als das Gehäuse Plätze hat.** Sechs Ports in einem 4-Bay-Gehäuse sind verschwendetes Geld; acht Ports in einem 6-Bay-Gehäuse zählen nur dann als Zukunftssicherung, wenn das Gehäuse tatsächlich erweiterbar ist.
6. **Out-of-Band-Verwaltung übersehen.** Bei jedem Headless-Einsatz — ein Lagerraum in der Kanzlei, ein Lab im Colocation-Rack — spart vPro oder IPMI jedes Mal einen Vor-Ort-Besuch, wenn ein Bootloader spinnt.
7. **Ein Board mit verlötetem Speicher kaufen, ohne vorher den Speicherbedarf zu berechnen.** Verlöteter Speicher ist mit der Bestellung endgültig, daher muss die Spitzenlast vorab berechnet werden.

## IX. Häufig gestellte Fragen

### Braucht ein Heim-NAS ECC-Speicher?

Für private Fotos und Medien ist ECC ein Bonus, keine Voraussetzung — 32 GB Non-ECC-DDR4 sind völlig ausreichend. ECC wird wichtig, wenn Daten nicht wiederherstellbar sind oder stille Korruption rechtliche oder finanzielle Folgen hat, weshalb Kanzleien und Steuerbüros ECC als harte Anforderung behandeln müssen.

### Wie viele Docker-Container oder 4K-Transcodes schafft eine stromsparende eingebettete CPU?

Ein stromsparender Vierkerner betreibt problemlos ein Dutzend leichter Container plus Plex oder Jellyfin, weil das Transcoding von der integrierten GPU statt von der CPU erledigt wird. Bei 4K HEVC sind 1–2 gleichzeitige Hardware-Transcodes realistisch; darüber hinaus braucht es eine Multicore-Plattform oder eine dedizierte GPU. Meist stößt der Speicher vor der CPU an seine Grenze — 32 GB sind die praktische Obergrenze dieser Plattformklasse.

### Reicht 2,5GbE für den Schnitt, oder ist 10GbE Pflicht?

2,5GbE erreicht in der Praxis rund 280 MB/s — genug für Single-Stream-1080p-Schnitt und proxy-basierte 4K-Workflows. Nativer 4K- oder 8K-Online-Schnitt und mehrere gleichzeitige Workstations erfordern 10GbE — entweder ein Board mit nativem Dual-10GbE oder ein Ansatz mit vier 2,5GbE-Ports in Aggregation.

### Warum kauft eine kleine Kanzlei nicht einfach ein Fertig-NAS?

Ein Fertig-NAS ist eine vernünftige Wahl, wenn die Kanzlei kein IT-Personal und keine Wachstumserwartung hat. Selbstbau wird attraktiv, wenn Sie ECC-Speicher zu einem bestimmten Preisniveau brauchen, Betriebssystem und Snapshot-Richtlinie selbst kontrollieren wollen oder erwarten, dass das Archiv ein Gerät mit fester Platzanzahl überwächst. Der Kompromiss: Integration und Support liegen bei Ihnen.

### Wie erweitert man ein Mini-ITX-Board mit nur sechs SATA-Ports auf zehn Laufwerke?

Über den PCIe-Slot. Ein offener PCIe-3.0-x4-Slot nimmt eine SATA-Controller-Karte auf, oder ein M.2-auf-SATA-Adapter bricht den M.2-Slot heraus. Wenn das Zielsystem TrueNAS oder ein anderes ZFS-System ist, achten Sie darauf, dass die Erweiterungskarte im IT- oder AHCI-Modus läuft, nicht im Hardware-RAID-Modus.

### Reichen 32 GB verlöteter Speicher?

Für eine Medienbibliothek, ein Dutzend Container und lokale KI-Inferenz mit kleinen Modellen sind 32 GB Hochfrequenz-Speicher ausreichend und spürbar schneller als gestecktes DDR4. Zur Einschränkung wird es, wenn Sie mehrere große VMs betreiben wollen oder das Working Set Ihres ZFS-Pools etwa 20 GB übersteigt. Dann ist eine gesteckte Plattform mit 128-GB-Obergrenze die langfristig sicherere Wahl.

### Braucht Plex- oder Jellyfin-Transcoding eine dedizierte GPU?

Nein. Aktuelle Generationen der Intel-Integrierten-Grafik unterstützen Hardware-Transcoding über Quick Sync. Eine dedizierte GPU lohnt sich erst bei sehr vielen gleichzeitigen 4K-Streams oder wenn KI-Lasten das übersteigen, was die NPU leisten kann.

### Kann ein Consumer-Mainboard im Homelab 24/7 laufen?

Ja, sofern das Kühlkonzept ausreicht. Eine Plattform mit niedriger TDP und konfigurierbaren Lüfterkurven ist für Dauerbetrieb im kleinen Gehäuse ausgelegt. Die realen Risiken sind Staubansammlung, unzureichender Luftstrom bei gestapelten Laufwerken und ein unterdimensioniertes Netzteil — nicht die Plattform selbst.

## X. Fazit: Szenario festlegen, dann drei Zahlen fixieren

Es gibt kein universell optimales NAS-Mainboard, nur ein Mainboard, das zu einer bestimmten Last passt. Sobald Sie aufhören, Spezifikationstabellen anzustarren, und vom Einsatzfall ausgehen, wird der Auswahlprozess kurz: Szenario festlegen, dann drei Zahlen fixieren — wie viele Plätze Sie jetzt und in drei Jahren brauchen, wie viel Netzwerkbandbreite Ihre Last tatsächlich verbraucht und wie hoch die Speicherobergrenze sein muss, die System und Dienste benötigen. Alles andere ist Detail.

| Wenn Ihre Hauptanforderung ist …                 | Wesentliche Spezifikationsanforderungen                                                       |
|--------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Niedrigste Leerlaufleistung für 24/7-Heimbetrieb | CPU-Package-Power ≤10 W, 6 native SATA, Dual 2,5GbE, 32 GB Speicherobergrenze                 |
| Lokale KI-Inferenz ohne Cloud-Abhängigkeit       | Integrierte NPU oder x8-PCIe-Slot, 32–64 GB Hochfrequenz-Speicher, 2–4 NVMe, 2,5GbE zum Start |
| Datenintegrität und Fernverwaltung               | ECC-fähiger Server-Chipsatz, vPro oder IPMI, 8 SATA + 3 NVMe                                  |
| Kerndichte pro Watt für Virtualisierung          | 6 Kerne / 12 Threads bei 15 W, vier 2,5GbE, 64 GB Speicherobergrenze                          |
| Speicherobergrenze und Erweiterungsflexibilität  | 128 GB DDR4, 8 SATA + 4 NVMe, drei PCIe-Slots                                                 |

**Nächster Schritt:** Nehmen Sie diese drei Zahlen und filtern Sie damit Mainboards — zuerst nach Platzanzahl aussortieren, dann nach Speicherobergrenze, dann nach Netzwerk und Erweiterung. Wenn der Redundanzplan noch nicht steht, lesen Sie den [NAS-RAID-Leitfaden](https://www.nasboost.com/de/the-complete-nas-raid-guide-secure-your-data-performance-2026/), bevor Sie sich auf eine Platzanzahl festlegen.
