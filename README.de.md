# reefbeat⚡Backup

> Teil des [**ReefTech-Projekt-Ökosystems**](https://elwinmage.github.io/reeftank/de.html)
>
> <a href="https://elwinmage.github.io/elwintech/de/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> ReefTech ist der Aquarium-Bereich von [**ElwinTech**](https://elwinmage.github.io/elwintech/de/) — das ganze Haus in Home Assistant, mit seiner animierten 3D-Ansicht.
<p align="center">
  <img src="icon.png"  width="50%"/>
</p>

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

# Supported Languages: [<img src="https://flagicons.lipis.dev/flags/4x3/gb.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.md) [<img src="https://flagicons.lipis.dev/flags/4x3/fr.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.fr.md) [<img src="https://flagicons.lipis.dev/flags/4x3/de.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.de.md) [<img src="https://flagicons.lipis.dev/flags/4x3/es.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.es.md) [<img src="https://flagicons.lipis.dev/flags/4x3/it.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.it.md) [<img src="https://flagicons.lipis.dev/flags/4x3/nl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.nl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pt.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pt.md)

---
Eigenständiges System zur Überwachung und Verwaltung einer Notstrombatterie für Red-Sea-Riffaquarien (ReefWave, ReefRun, DC Skimmer, DC Pump).

<!-- ecosystem:start -->

## Verwandte Projekte

Die ReefTech-Projekte greifen ineinander: die Integrationen bringen Ihre Geräte in Home Assistant, die Karte zeigt und steuert sie, und das Backup hält sie bei einem Stromausfall am Laufen. Jedes funktioniert auch für sich allein.

<p align="center"><a href="https://elwinmage.github.io/reeftank/"><img src="https://raw.githubusercontent.com/Elwinmage/reeftank/main/assets/flower/ecosystem-flower.png" width="480" alt="ReefTech project ecosystem" /></a></p>

<table>
  <tr>
    <th width="100px"></th>
    <th>Projekt</th>
    <th>Funktion</th>
    <th>Arbeitet mit</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/main/icon.png" width="64" alt="ha-reefbeat-component" /></td>
    <td>🐠<br /><a href="https://github.com/Elwinmage/ha-reefbeat-component"><b>ha-reefbeat-component</b></a></td>
    <td>Red Sea ReefBeat-Geräte, lokal gesteuert ohne Cloud: ReefATO+, ReefControl, ReefControl-Power, ReefDose, ReefLed, ReefMat, ReefRun und ReefWave.<br />Alarm-Blueprint für abweichende Modi, Kalibrierungen und niedrigen Akkustand. <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/refs/heads/main/blueprints/automation/redsea_alerts.en.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled." /></a></td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-aquamedic-component/main/icon.png" width="64" alt="ha-aquamedic-component" /></td>
    <td>🌊<br /><a href="https://github.com/Elwinmage/ha-aquamedic-component"><b>ha-aquamedic-component</b></a></td>
    <td>Aqua Medic-Pumpen über die Gizwits-Cloud-API: EcoDrift- und SmartDrift-Strömungspumpen, DC Runner Rückförder- und Abschäumerpumpen, Reefdoser EVO 1, EVO 3 und EVO 5 Dosierpumpen.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-vson-component/main/icon.png" width="64" alt="ha-vson-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-vson-component"><b>ha-vson-component</b></a></td>
    <td>VSON-Futterautomaten über die VSON-Cloud-API: der WP8621 (Füttern, Akku, Warnung bei wenig Futter) und generische Erkennung jedes anderen VSON-Geräts. Der WP8621 kann auch vollständig lokal mit ESPHome laufen.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-maintenance-component/main/icon.png" width="64" alt="ha-reef-maintenance-component" /></td>
    <td>🐙<br /><a href="https://github.com/Elwinmage/ha-reef-maintenance-component"><b>ha-reef-maintenance-component</b></a></td>
    <td>Reinigungs- und Verschleißverfolgung für Geräte, die Home Assistant nicht erreicht: Strömungspumpen, Rückförderpumpen, Abschäumer, Reaktoren, alles was von Hand gewartet wird.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-card/main/icon.png" width="64" alt="ha-reef-card" /></td>
    <td>🪸<br /><a href="https://github.com/Elwinmage/ha-reef-card"><b>ha-reef-card</b></a></td>
    <td>Interaktive grafische Ansicht jedes Geräts auf Ihrem Dashboard und der einzige Weg, erweiterte Zeitpläne zu bearbeiten. Liest die vier Integrationen über den gemeinsamen <code>reef_role</code>-Vertrag, ohne Konfiguration auf Kartenseite. Zeichnet außerdem die Energieflüsse von reefbeatEnergyBackup. Ihre Aquariumkarte erweckt Ihr Becken mit ha-reeftank-component zum Leben.</td>
    <td>alle vier Integrationen und ha-reeftank-component für das Aquarium</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reeftank-component/main/icon.png" width="64" alt="ha-reeftank-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-reeftank-component"><b>ha-reeftank-component</b></a></td>
    <td>Ein lebendiges Bild Ihres Beckens auf dem Dashboard: Ihr Foto, beleuchtet von Ihren echten Lampen, mit animierten Fischen und Korallen und Ihren Geräten und Entitäten darauf. Speichert die Aquarien und ihren Besatz, protokolliert die Fütterungen.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reeftank-catalog/main/icon.png" width="64" alt="reeftank-catalog" /></td>
    <td>🐡<br /><a href="https://github.com/Elwinmage/reeftank-catalog"><b>reeftank-catalog</b></a></td>
    <td>Fische, Korallen und Texturen der Aquariumkarte, von ha-reeftank-component heruntergeladen und aktuell gehalten.</td>
    <td>ha-reeftank-component</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reef-colorimeter/main/icon.png" width="64" alt="reef-colorimeter" /></td>
    <td>🧪<br /><a href="https://github.com/Elwinmage/reef-colorimeter"><b>reef-colorimeter</b></a></td>
    <td>Eine 3D-gedruckte Kammer und eine ESP32-S3-Kamera, die kolorimetrische Wassertests (Nitrat, Nitrit, Iod…) anstelle des Auges lesen, allein oder aus Home Assistant. Die Werte werden in ha-reeftank-component gespeichert, mit ihrer Tendenz und der Dosis, die eine ReefDose oder ein Reefdoser EVO in assistierter Dosierung daraus vorschlägt, angewendet nach Ihrem Ja.</td>
    <td>ha-reeftank-component, und ha-reefbeat-component oder ha-aquamedic-component für die assistierte Dosierung</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-blueprints/main/icon.png" width="64" alt="ha-reef-blueprints" /></td>
    <td>🐬<br /><a href="https://github.com/Elwinmage/ha-reef-blueprints"><b>ha-reef-blueprints</b></a></td>
    <td>Automatisierungs-Blueprints für das gesamte Ökosystem: überfällige Wartungen, über den <code>reef_role</code>-Vertrag gefunden, nicht mehr erreichbare Geräte, ein regelmäßiger Heizertest und eine Relaisüberwachung. Acht Sprachen.</td>
    <td>alle vier Integrationen</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/icon.png" width="64" alt="reefbeatEnergyBackup" /></td>
    <td>⚡<br /><b>reefbeatEnergyBackup</b><br /><i>(dieses Repository)</i></td>
    <td>Batterie-Backup bei Stromausfall. Ein 24V LiFePO₄-Pack, gesteuert von einem Raspberry Pi, mit schrittweiser Reduzierung der Pumpendrehzahl je nach Ladezustand.</td>
    <td>eigenständig oder zusammen mit ha-reefbeat-component und ha-reef-card</td>
  </tr>
</table>

Alle zusammen sind auf der [ReefTech-Projektseite](https://elwinmage.github.io/reeftank/) dokumentiert.

<!-- ecosystem:end -->

## ⚡ Funktionen

- **Batterieüberwachung** per INA226 (I2C, primär) + Victron BLE (optionale Ergänzung für den Ladegerätestatus)
- **Sofortige Ausfallerkennung** über ein 230-V-Relais an einem GPIO
- **Stufenweise Drosselung der Pumpen** — SoC-basierte Stufen, automatisch aus einer Zielautonomie berechnet
- **Steuerung pro Gerät** — jede ReefWave / ReefRun / jeder Skimmer erhält pro Stufe eine eigene Intensität
- **Netzwerk-Failover in 3 Stufen** — normales WLAN → Wiederverbinden → eigenständiger Hotspot
- **Push-Benachrichtigungen** — über [ntfy.sh](https://ntfy.sh) (kostenlos, ohne Konto) + 4G-LTE-Ausweichweg
- **4G-Internet-Gateway** — bei aktivem Hotspot wird der ReefBeat-Verkehr über 4G geleitet, sodass die Red-Sea-App weiter funktioniert
- **Home-Assistant-Integration** — MQTT-Autodiscovery (10 Sensoren + Ladegerät bei Victron)
- **MQTT-Puffer mit Nachsendung** — Daten aus einem HA-Ausfall gehen nie verloren
- **Automatische Erkennung** — durchsucht Ihr Netzwerk bei der Einrichtung nach ReefBeat-Geräten
- **Überwachung des Poseidon-Modus** — beobachtet das MQTT-Relay von [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) und schaltet die Geräte in den Normalmodus zurück, wenn es ausfällt
- **Selbstaktualisierung** — prüft GitHub auf neue Versionen, Update-Entität in HA mit Schaltfläche „Installieren“
- **Geplanter Neustart** — automatischer Neustart des RPi per cron, wird im Batteriebetrieb übersprungen
- **Zweisprachig** — Oberfläche FR/EN je nach Systemsprache

## 📋 Inhaltsverzeichnis

- [Schnellinstallation](#-schnellinstallation)
- [Ausbaustufen der Hardware](#-ausbaustufen-der-hardware)
  - [Stufe 1 — Grundaufbau](#stufe-1--grundaufbau)
  - [Stufe 2 — Normaler Aufbau (empfohlen)](#stufe-2--normaler-aufbau-empfohlen)
  - [Stufe 3 — Erweiterter Aufbau](#stufe-3--erweiterter-aufbau)
  - [Autonomie erhöhen](#autonomie-erhöhen)
- [Konfiguration](#️-konfiguration)
- [Home Assistant](#-home-assistant)
- [Blueprint für den Batterietest](#-blueprint-für-den-automatischen-batterietest)
- [Push-Benachrichtigungen](#-push-benachrichtigungen-ntfysh)
- [Überwachung des Poseidon-Modus](#-überwachung-des-poseidon-modus)
- [Projektstruktur](#-projektstruktur)
- [Fehlerbehebung](#-fehlerbehebung)

---

## 🚀 Schnellinstallation

```bash
curl -sL https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/install.sh | sudo bash
```

Das Installationsprogramm:

1. Lädt die neueste Version herunter
2. Aktiviert bei Bedarf I2C auf dem Pi (`raspi-config nonint do_i2c 0`)
3. Installiert `python3-rpi-lgpio` (kompatibel mit Pi 5 / Kernel 6.6+) und die Python-Abhängigkeiten
4. Startet den interaktiven Assistenten, der:
   - das Netzwerk nach ReefBeat-Geräten durchsucht
   - die WLAN-SSID und die MAC-Adressen Ihrer Geräte ausliest
   - Ihr Raspberry-Pi-Modell automatisch erkennt
   - die SoC-Stufen aus einer **Zielautonomie** berechnet (12 h, 24 h…)
   - Batterie, INA226-Überwachung + optionales Victron und MQTT konfiguriert
5. Installiert und aktiviert den systemd-Dienst
6. Startet den Dienst auf Wunsch sofort

## 🔄 Dienstverwaltung

Das Installationsprogramm legt einen systemd-Dienst namens `reefbeat-energy-backup` an:

```bash
# Status
sudo systemctl status reefbeat-energy-backup

# Start / stop / restart
sudo systemctl start reefbeat-energy-backup
sudo systemctl stop reefbeat-energy-backup
sudo systemctl restart reefbeat-energy-backup

# Live logs
sudo journalctl -u reefbeat-energy-backup -f

# Disable auto-start on boot
sudo systemctl disable reefbeat-energy-backup
```

Um jederzeit neu zu konfigurieren:

```bash
python3 ~/scripts/reefbeatEnergyBackup/configure.py
sudo systemctl restart reefbeat-energy-backup
```

---

## 🔧 Ausbaustufen der Hardware

Das System wird in drei Stufen aufgebaut, von denen jede Funktionen hinzufügt. Sie können mit Stufe 1 beginnen und schrittweise ausbauen.

### Stufe 1 — Grundaufbau

<p align="center">
  <img src="docs/images/level1.png" alt="level1">
</p>

> **Ziel**: die Pumpen bei Stromausfällen aus der Batterie versorgen, ohne Überwachung oder Automatisierung.

#### 📦 Hardware

| Komponente | Empfohlenes Modell | Ca.-Preis |
|---|---|---|
| ![Battery](docs/images/batterie.png) **LiFePO₄-Batterie 24V 60Ah** *(Ladegerät 24V/5A inklusive)* | [Kepworth 24V 60Ah](https://www.amazon.fr/dp/B0F3X3LB9K) | ~260 € |
| ![Jack connector](docs/images/jack.png) **Hohlstecker-Adapter für ReefWave** | Hohlstecker 5,5 × 2,1 mm auf offene Adern | ~5 € |
| ![RSRun connector](docs/images/rsrun.png) **4-poliger IP68-Stecker für ReefRun/Skimmer** | [4-poliger IP68-Stecker](https://fr.aliexpress.com/item/1005009386771716.html) | ~5 € |
| Verkabelung (2,5 mm² rot/schwarz, Kabelschuhe, Schrumpfschlauch, 15A-Sicherung) | — | ~20 € |

**Budget Stufe 1: ~290 €**

> 🔊 **Hinweis zur Lautstärke**: Das mit der Kepworth-Batterie gelieferte Ladegerät hat einen aktiven Lüfter, der relativ laut ist. Wenn Sie es in der Nähe eines Wohnbereichs installieren möchten, stellen Sie es weiter weg auf (Hauswirtschaftsraum, Garage) oder gehen Sie direkt zu [Stufe 3](#stufe-3--erweiterter-aufbau) mit dem Victron-Blue-Smart-Ladegerät, das deutlich leiser ist (passive Kühlung bei geringer Ladung).

#### 🔌 Schaltplan

```
                 230 V
                   │
                   ▼
            ┌─────────────┐
            │   Charger   │
            │ 24V 5A inc. │ ← included with battery
            └──────┬──────┘
                   │  24V DC
                   ▼
            ┌─────────────┐
            │   Battery   │
            │  LiFePO₄    │  ← stores energy
            │  24V 60Ah   │
            └──────┬──────┘
                   │  24V DC (with 15A fuse)
        ┌──────────┼──────────┐
        │          │          │
        ▼          ▼          ▼
    ┌───────┐ ┌────────┐ ┌─────────┐
    │ReefRun│ │ReefWave│ │DC Skim. │
    │+pumps │ │  jack  │ │connect. │
    └───────┘ └────────┘ └─────────┘
```

#### 📝 Funktionsweise

Das Prinzip: **Die Batterie sitzt in Reihe zwischen Ladegerät und Verbrauchern**. Sie wird vom Ladegerät (bei der Kepworth-Batterie inklusive) ständig in Erhaltungsladung voll gehalten und übernimmt die Versorgung automatisch, wenn das Netz ausfällt — ohne Umschalter, ohne Elektronik dazwischen.

- **ReefWave**: verwendet den **Hohlstecker 5,5 × 2,1 mm** (Plus innen)
- **ReefRun und DC Skimmer**: verwenden den **wasserdichten 4-poligen IP68-Stecker** (die Pumpe hat ihren eigenen Regler, ungeregelte 24V sind in Ordnung)
- Das mitgelieferte Ladegerät bleibt dauerhaft eingesteckt: Es wechselt nach Erreichen der Vollladung automatisch in die Erhaltungsladung

#### 🔌 Anleitung zur Kabelanfertigung

##### ReefWave — Hohlstecker 5,5 × 2,1 mm

<p align="center">
  <img src="docs/images/jack-polarity.png" alt="Jack polarity +24V center" width="200">
</p>

| Pin | Anschluss |
|-----|-----------|
| **Mittelstift** (innen) | **+24V** |
| **Außenhülse** | **GND (−)** |

Standardpolarität mit Plus innen. Löten oder crimpen Sie eine rote 2,5-mm²-Ader an den Mittelstift und eine schwarze Ader an die Hülse.

##### ReefRun / DC Skimmer — 4-poliger IP68-Stecker

<p align="center">
  <img src="docs/images/rsrun-pinout.png" alt="IP68 4-pin connector pinout" width="300">
</p>

| Pin | Farbe | Anschluss |
|-----|-------|-----------|
| **1** (rot) | Rot | **+24V** |
| **2** (rot) | Rot | **+24V** |
| **3** (weiß) | Schwarz | **GND (−)** |
| **4** (weiß) | Schwarz | **GND (−)** |

> ⚠️ **Wichtiger Unterschied:**
>
> - **DC Skimmer** (ein Motor): Sie müssen nur die **Pins 1 und 3** verdrahten (+24V und GND). Die Pins 2 und 4 können unbelegt bleiben.
> - **Rückförderpumpe (ReefRun)**: Sie **müssen alle 4 Pins verdrahten** — Pins 1+2 für +24V, Pins 3+4 für GND. Die Rückförderpumpe zieht mehr Strom und nutzt beide Pinpaare, um die Last zu verteilen. Nur 2 Pins zu verdrahten kann den Stecker überhitzen.

> 🔴 **KRITISCH — vor dem Anschluss an die Batterie mit einem Multimeter prüfen!**
>
> 1. Stellen Sie das Multimeter auf **Gleichspannung**
> 2. Halten Sie die Messspitzen an Pin 1 (+) und Pin 3 (−) des fertigen Kabels
> 3. Schließen Sie es kurz an die Batterie an
> 4. Prüfen Sie, dass Sie **+24V bis +28V** ablesen (nicht negativ!)
> 5. Eine vertauschte Polarität **zerstört** den ReefBeat-Controller sofort
>
> **Prüfen Sie jedes Kabel vor dem ersten Einsatz doppelt. Eine zweite Chance gibt es nicht.**

> ⚠️ **Sicherheit**: Eine **15A-Sicherung** am Pluspol der Batterie, direkt hinter der Batterie, ist Pflicht. Dieser Wert passt zur Belastbarkeit des 2,5-mm²-Kabels (max. ~16A) und lässt bequem Reserve gegenüber dem typischen Spitzenverbrauch von ~9A (2× ReefWave 45 + ReefRun 12000 + Skimmer + Pi). Bei einem Kurzschluss auf der Verbraucherseite rettet sie die Batterie (und Ihr Haus).

> 🔧 **Problem mit dem Becher-voll-Sensor des DC Skimmers**: Bei Versorgung aus der LiFePO₄-Batterie (26-27V statt der ursprünglichen 24V) wird der **Becher-voll-Sensor des Skimmers unzuverlässig** — er löst selbst nach einer Neukalibrierung falsche „Becher voll“-Alarme aus. Das ist eine Hardware-Grenze der Sonde bei höherer Spannung.
>
> **Empfohlene Abhilfe**: Setzen Sie einen [DC-DC-Abwärtswandler LM2596](https://www.amazon.fr/dp/B0FLYNNNW) (~2€) zwischen den Batteriebus und nur den Skimmer, eingestellt auf 24,0V Ausgangsspannung.
>
> <p align="center">
>   <img src="docs/images/lm2596.png" alt="LM2596 DC-DC buck converter" width="200">
> </p>
>
> Schließen Sie ihn an den IP68-Stecker des Skimmers an (nur Pins 1+3). Kalibrieren Sie den Bechersensor danach über die ReefBeat-App, die Integration [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) oder die [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) neu. ReefWave und ReefRun bleiben direkt an der Batterie — sie arbeiten bei 26-27V einwandfrei.

#### ✅ Was Sie erhalten

- Unterbrechungsfreie Versorgung bei Ausfällen (Autonomie ~6-12 h je nach Pumpen)
- Kein Eingreifen nötig, wenn der Strom ausfällt
- Keine Überwachung, keine Drosselung: Die Pumpen laufen mit 100 %, bis die Batterie leer ist

#### ❌ Einschränkungen

- Kein Einblick in den Batteriezustand
- Keine Drosselung: Die Batterie leert sich schnell, alles schaltet auf einmal ab
- Risiko wiederholter Tiefentladung → beschleunigte Alterung

---

### Stufe 2 — Normaler Aufbau *(empfohlen)*


<p align="center">
  <img src="docs/images/level2.png" alt="level2">
</p>

> **Ziel**: Echtzeitüberwachung der Batterie, automatische Ausfallerkennung und stufenweise Drosselung der Pumpen nach SoC hinzufügen. Das ist die **empfohlene** Stufe für eine dauerhafte Installation.

#### 📦 Zusätzliche Hardware (zu Stufe 1)

| Komponente | Empfohlenes Modell | Ca.-Preis |
|---|---|---|
| ![INA226](docs/images/ina226.png) **INA226-Modul 0-36V/20A** (2-mΩ-Shunt auf der Platine) | [Fasizi INA226 20A](https://www.amazon.fr/dp/B0B7MYYT2V) | ~14 € |
| ![Pi](docs/images/rpi.png) **Raspberry Pi 3 B+** (oder neuer) | [Pi 3 B+ 1GB bei Kubii](https://www.kubii.com/fr/cartes-nano-ordinateurs/2119-raspberry-pi-3-modele-b-1-gb-kubii-5056561800318.html) | ~40 € |
| microSD 16 GB Class 10 + USB-Netzteil für den Pi | — | ~15 € |
| DC-DC-Wandler 24V → 5V 3A für den Pi | Abwärtsregler (Buck) | ~8 € |
| ![Finder](docs/images/finder.png) **Relais Finder 40.61.8.230.4000** (230V-Spule, 1 Wechsler) | [Finder 40.61](https://www.amazon.fr/dp/B003A611AE) | ~12 € |
| ![Support](docs/images/support.png) **DIN-Sockel Finder 95.95.3** | [Finder 95.95.3](https://www.amazon.fr/dp/B0018L99AC) | ~8 € |
| 35-mm-Hutschiene (10 cm) + kleines Elektrogehäuse | — | ~15 € |

**Zusätzliches Budget: ~112 €** — **Gesamtbudget Stufe 2: ~402 €**

#### 🔌 Schaltplan

```
                 230 V ─────┬───────────────┐
                            │               │
                            ▼               ▼
                     ┌─────────────┐   ┌──────────┐
                     │   Charger   │   │  Relay   │
                     │ Victron 24V │   │  Finder  │
                     └──────┬──────┘   │   40.61  │
                            │ 24V      │  coil    │
                            ▼          │   230V   │
                     ┌─────────────┐   └────┬─────┘
                     │   Battery   │        │ NO/NC
                     │  LiFePO₄    │        │ contact
                     └──────┬──────┘        │
                            │ 24V           │
                     ┌──────────────┐       │
                     │ Shunt INA226 │       │
                     └──┬───────┬───┘       │
                   I2C  │       │ 24V       │
                 SDA/SCL│       ▼           │
                        │ ┌────────────┐    │
                        │ │DC-DC 24V→5V│    │
                        │ └─────┬──────┘    │
                        │       │ 5V        │
                        │       ▼           │
                        │ ┌────────────┐    │
                        └─│Raspberry Pi│◄───┘
                          │  GPIO 26   │ GPIO state
                          │  GPIO 2 SDA│
                          │  GPIO 3 SCL│
                          └────────────┘
                                │
                                ▼
                  ReefRun / ReefWave / DC Skimmer
```

#### 📝 Details zur Verdrahtung

**Verdrahtung des INA226-Shunts** (das Wichtigste):

Das INA226-Modul muss **in Reihe am Pluspol der Batterie** sitzen, zwischen der Batterie und allen Verbrauchern. Nur so kann es den Nettostrom messen, der hinein- und herausfließt.

```
Battery (+) ──► [IN+ shunt INA226 IN−] ──► Bus + 24V ─┬─► Charger (output)
                                                        ├─► DC-DC to Pi
                                                        ├─► ReefRun
                                                        ├─► ReefWave
                                                        └─► DC Skimmer

Battery (−) ──────────────────────────► Bus − (common)
```

Der Shunt sieht:
- **positiven Strom** = die Batterie entlädt sich (versorgt die Verbraucher)
- **negativen Strom** = die Batterie wird geladen (vom Ladegerät)

**Verdrahtung des Relais zur Ausfallerkennung**:

Das Finder 40.61.8.230 ist ein **Detektor für fehlende Netzspannung**: Seine Spule wird mit 230V versorgt, seine Schließer-/Öffnerkontakte schalten um, wenn das Netz ausfällt.

| Klemme am Sockel 95.95.3 | Anschluss |
|---|---|
| A1 | 230V Phase |
| A2 | 230V Neutralleiter |
| 11 (Wurzel) | GND des Pi (Pin 39) |
| 12 (Öffner) | Pin 37 des Pi (GPIO 26, mit internem Pull-up) |

Netz in Ordnung → Spule angezogen → Öffnerkontakt offen → der GPIO liest 1 (auf 3,3V gezogen).
Ausfall → Spule fällt ab → Öffnerkontakt schließt → GPIO auf GND gezogen, liest 0.

**Verbindungen Pi → INA226** (4 Adern):

| GPIO des Pi | INA226 |
|---|---|
| Pin 1 (3.3V) | VCC |
| Pin 6 (GND) | GND |
| Pin 3 (GPIO 2 SDA) | SDA |
| Pin 5 (GPIO 3 SCL) | SCL |

#### ✅ Was Sie erhalten

- **Echtzeitüberwachung**: Spannung, Strom und Leistung der Batterie, SoC per Coulomb-Zählung
- **Ausfallerkennung in < 1 Sekunde** über das Relais
- **Automatische Drosselung**: Die ReefWaves gehen mit sinkendem SoC auf 70 %, dann 50 %, dann 10 %; der Skimmer schaltet im Überlebensmodus ab; usw.
- **Konfigurations-Snapshots**: Beim Ausfall wird die ursprüngliche Pumpenkonfiguration auf die Platte geschrieben; bei Netzrückkehr wird sie identisch wiederhergestellt
- **MQTT-Puffer**: Solange HA nicht erreichbar ist (bei einem echten Ausfall fast immer), werden die Messwerte lokal gespeichert und nachgesendet, sobald der Broker zurück ist → Sie erhalten die **vollständige Entladekurve** in HA
- **Netzwerk-Failover**: Fällt auch der WLAN-Router aus, wechselt der Pi in den Hotspot-Modus, um erreichbar zu bleiben

---

### Stufe 3 — Erweiterter Aufbau

<p align="center">
  <img src="docs/images/level3.png" alt="level3">
</p>

> **Ziel**: Fernüberwachung des Ladegeräts, einen vernetzten Leitungsschutzschalter für **geplante Entladetests** und einen 4G-LTE-Ausweichweg für Benachrichtigungen hinzufügen, wenn alle Netze ausgefallen sind.
>
> Die drei Ergänzungen dieser Stufe sind **unabhängig** voneinander — Sie können sie beliebig kombinieren:

| Ergänzung | Zweck | Einzeln installierbar? |
|---|---|---|
| 🔌 **Victron-BLE-Ladegerät** | Leises Ladegerät + Ladegerätestatus in HA | ✅ Ja |
| ⚡ **Vernetzter Leitungsschutzschalter** | Automatisierte Entladetests aus HA | ✅ Ja |
| 📶 **4G-LTE-Modul** | Benachrichtigungen + Zugang zur ReefBeat-Cloud bei WLAN-Ausfall | ✅ Ja |

#### 📦 Zusätzliche Hardware (zu Stufe 2)

| Komponente | Empfohlenes Modell | Ca.-Preis |
|---|---|---|
| ![Charger BLE](docs/images/chargeur.png) **Victron Blue Smart IP22 24/12** *(ersetzt das Kepworth-Ladegerät — leise + BLE)* | [Victron Blue Smart IP22 24/12](https://www.amazon.fr/dp/B08P4Z8NL6) | ~155 € |
| ![Circuit breaker](docs/images/disjoncteur.png) **Vernetzter WLAN-Leitungsschutzschalter 16A mit Zähler** | [Tongou TO-Q-SY1-JWT](https://www.amazon.fr/dp/B08ND2RGX8) | ~30 € |
| ![SIM7600G-H](docs/images/sim7600g-h.png) **4G-HAT SIM7600G-H** *(empfohlen — auf dem Pi integriert, RNDIS)* | [Kubii SIM7600G-H HAT](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) | ~75 € |
| ![DC-DC 5V](docs/images/dcdc-5v.png) **DC-DC-Modul 24V→5V 5A** *(mit SIM7600-HAT erforderlich — der USB-Anschluss der Batterie allein kann nicht beide versorgen)* | [DC-DC Buck 9-36V to 5.2V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) | ~2.50 € |

*Oder alternativ zum SIM7600:*

| Komponente | Empfohlenes Modell | Ca.-Preis |
|---|---|---|
| ![Huawei E3372h](docs/images/huawei-e3372h-320.png) **4G-USB-Stick Huawei E3372h-320** *(Plug-and-play, keine zusätzliche Versorgung nötig)* | [Huawei E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) | ~40 € |
| **USB-Tethering von einem Smartphone** *(keine zusätzliche Hardware, Telefon über den USB-Anschluss des RPi versorgt)* | — | 0 € |

**Maximales zusätzliches Budget: ~262 €** (alle drei mit SIM7600) — **Gesamtbudget Stufe 3: ~664 €**

#### 🔌 Schaltplan

```
        230 V ──► [Tongou Wi-Fi breaker] ──┬──────────────┐
                                            │              │
                                            ▼              ▼
                                     ┌─────────────┐   ┌──────────┐
                                     │  Charger    │   │  Relay   │
                                     │Victron BLE  │   │  Finder  │
                                     │24/12 Smart  │   │detection │
                                     └──────┬──────┘   └────┬─────┘
                                            │ 24V           │
                                            ▼               │
                                     ┌─────────────┐        │
                                     │   Battery   │        │
                                     └──────┬──────┘        │
                                            │ 24V           │
                                     [shunt INA226]         │
                                            │               │
                                            ▼               │
                                      (loads)               │
                                                            │
                                      ┌──── Wi-Fi ───┐      │
                                      │              │      │
                                      ▼              ▼      │
                                Home Assistant   Raspberry Pi
                                (Tongou            GPIO 26 ◄┘
                                 integration)       │
                                      │           USB │
                                      │ BLE          ▼
                                      ▼        ┌───────────┐
                                Victron charger │  Huawei   │
                                (real-time)     │ E3372h    │
                                                │  4G LTE   │
                                                └───────────┘
```

#### 📝 Details

**Leitungsschutzschalter Tongou TO-Q-SY1-JWT**:

Ein modularer Schalter für die Hutschiene, per WLAN gesteuert (Tuya-Protokoll, in HA einbindbar über [Local Tuya](https://github.com/rospogrigio/localtuya) oder die offizielle Tuya-Cloud-Integration). Er liefert außerdem Echtzeitmessungen von kWh / V / A — nützlich, um zu prüfen, dass das Ladegerät beim Simulieren eines Ausfalls auf Batterie wechselt.

**Verdrahtung**: Der Schalter wird **direkt vor** dem Victron-Ladegerät und dem Finder-Relais eingebaut. Wenn Sie ihn aus HA ausschalten, ist das genau wie ein echter Stromausfall:

- Das Ladegerät liefert keinen Strom mehr
- Das Finder-Relais erkennt die fehlende Spannung → der Kontakt schaltet um
- Der Pi sieht den Ausfall über den GPIO und löst sofort die Drosselung aus

**Ladegerät Victron Blue Smart IP22 24/12 (mit BLE)**:

Ersetzt das mit der Batterie gelieferte Kepworth-Ladegerät. Neben Bluetooth Low Energy **ist es deutlich leiser**: passive Kühlung bei geringer Ladung, der Lüfter springt nur bei voller Ladeleistung über 8A an. Ideal, wenn das System in einem Wohnbereich steht.

Veröffentlicht in HA:
- Zustand des Ladegeräts (`storage` / `bulk` / `absorption` / `float`)
- Ausgangsspannung und -strom in Echtzeit
- Fehlercodes (Überhitzung, Batteriespannung außerhalb des Bereichs…)

Konfiguration: Holen Sie den **Verschlüsselungsschlüssel** aus der VictronConnect-App (Settings → Product Info → Instant Readout → „Show“) und geben Sie ihn im Konfigurationsassistenten ein.

**4G-HAT SIM7600G-H** *(empfohlen)*:

<p align="center">
  <img src="docs/images/sim7600g-h.png" alt="SIM7600G-H 4G HAT" width="300">
</p>

Der [SIM7600G-H-HAT](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) (~75€) wird per USB mit dem Raspberry Pi verbunden. LTE Cat4 mit 150 Mbit/s, weltweite Bänder, mit GNSS-Ortung.

Der Assistent konfiguriert ihn automatisch im **RNDIS-Modus** — das Modul erscheint als USB-Netzwerkschnittstelle (`usb0`) mit DHCP. Nach der Ersteinrichtung sind für die Daten weder PPP noch QMI noch AT-Befehle nötig.

**Ersteinrichtung** (übernimmt der Assistent):
1. APN konfigurieren: `AT+CGDCONT=1,"IP","your_apn"`
2. Auf RNDIS umschalten: `AT+CUSBPIDSWITCH=9011,1,1`
3. Das Modul startet neu → `usb0` erscheint mit IP per DHCP

Nach der Ersteinrichtung startet das Modul bei jedem Hochfahren des RPi automatisch im RNDIS-Modus — vollkommen eigenständig.

> ⚡ **Hinweis zur Versorgung**: Der eingebaute USB-Anschluss der Batterie kann den Pi allein versorgen (~2,1A), aber **nicht den Pi und den SIM7600-HAT zugleich**. Versorgen Sie den RPi beim Einsatz des SIM7600 per USB über ein [DC-DC-Abwärtsmodul 24V→5V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) (~2.50€), das am +24V-Bus der Batterie hängt.

**Test:** `python3 test_sim7600.py` führt eine vollständige Diagnose aus (seriell, SIM, Signal, Netz, Konnektivität).

**LTE-Überwachung**: Alle 10 Minuten (einstellbar) fragt das System das Modem per AT-Befehlen ab und veröffentlicht in HA: Signalstärke (dBm), Signalqualität, Betreiber, Netztyp (4G/3G/2G), SIM-Status, Modemmodell, Firmware, IMEI, IP und Verbindungsstatus.

##### Alternative Huawei E3372h-320

<p align="center">
  <img src="docs/images/huawei-e3372h-320.png" alt="Huawei E3372h-320" width="300">
</p>

Der [E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) (~40€) ist eine einfachere Plug-and-play-Lösung. Stecken Sie ihn einfach mit einer aktiven SIM-Karte in den USB-Anschluss des Pi — er legt eine virtuelle Ethernet-Schnittstelle (`eth1`) an, ohne Konfiguration. HiLink-Weboberfläche unter `http://192.168.8.1`.

> 🔑 **SIM-PIN**: Bei der Einrichtung erkennt der Assistent, ob die SIM eine PIN verlangt, gibt sie ein und schlägt vor, sie **dauerhaft zu deaktivieren**. Dringend empfohlen — sonst kann sich das Modem nach einem Stromzyklus nicht wieder verbinden.

##### Alternative USB-Tethering

Wenn Sie kein Modem kaufen möchten, können Sie ein **per USB angeschlossenes Smartphone** als 4G-/5G-Modem verwenden. Aktivieren Sie USB-Tethering am Telefon (Einstellungen → Netzwerk → Hotspot → USB-Tethering), schließen Sie es an den RPi an, und der Assistent erkennt es. Das Telefon wird per USB vom RPi versorgt (der an der Batterie hängt) und bleibt so während des Ausfalls geladen.

**4G-Internet-Gateway für die ReefBeat-Geräte** *(alle drei LTE-Optionen)*: Bei aktivem Hotspot des RPi arbeitet der RPi als NAT-Router — er leitet den Internetverkehr der (mit dem Hotspot verbundenen) ReefBeat-Geräte über 4G weiter. Die **Red-Sea-App funktioniert** während eines Stromausfalls **weiter**.

#### ✅ Was Sie erhalten

- **Fernsteuerung der Netzversorgung** der Batterie aus HA
- **Geplante Entladetests**: siehe den [Abschnitt zum Blueprint](#-blueprint-für-den-automatischen-batterietest)
- **Voller Einblick ins Ladegerät** (Modus, Strom, Fehler)
- **Messung des Gesamtverbrauchs** in kWh über den Tongou-Schalter
- **Benachrichtigungen selbst dann, wenn alles ausgefallen ist**, per 4G LTE
- **Die Red-Sea-App funktioniert weiter** bei Ausfällen (4G-Gateway)
- **LTE-Telemetrie in HA** — Signal, Betreiber, Netztyp, SIM-Status, IMEI

---

### Autonomie erhöhen

<p align="center">
  <img src="docs/images/level3_upgraded.png" alt="level3_upgraded">
</p>

> **Ziel**: die Batteriekapazität für längere Ausfälle verdoppeln (oder mehr).

Die einfachste und sicherste Methode ist, eine oder mehrere **identische Batterien parallel** hinzuzufügen. LiFePO₄-Batterien mit internem BMS (wie die Kepworth 24V 60Ah) unterstützen den Parallelbetrieb von Haus aus.

#### 📦 Hardware je zusätzlicher Batterie

| Komponente | Ca.-Preis |
|---|---|
| 1× identische LiFePO₄-Batterie 24V 60Ah | ~260 € |
| 2× Verbindungskabel 2,5 mm² (50 cm rot + 50 cm schwarz, gecrimpt) | ~10 € |
| 1× **15A-Sicherung** in der Leitung (eine je zusätzlicher Batterie) | ~3 € |

**Budget je +60 Ah: ~273 €**

#### 🔌 Schaltplan der Parallelschaltung

```
                Bus + (to charger and loads)
                      ▲
                      │
        ┌─────────────┼─────────────┐
        │             │             │
   [fuse]        [fuse]        [fuse]
   15 A          15 A          15 A
        │             │             │
   ┌────┴────┐   ┌────┴────┐   ┌────┴────┐
   │ Bat #1  │   │ Bat #2  │   │ Bat #3  │
   │24V 60Ah │   │24V 60Ah │   │24V 60Ah │
   └────┬────┘   └────┬────┘   └────┬────┘
        │             │             │
        └─────────────┼─────────────┘
                      │
                      ▼
                Bus − (common)
```

#### 📝 Wichtige Regeln

1. **Nur identische Batterien**: gleiche Marke, gleiches Modell, idealerweise gleiches Alter. Batterien unterschiedlicher Kapazität oder unterschiedlichen Alters zu mischen überlastet die schwächste → beschleunigte Alterung.
2. **Anfangsabgleich**: Laden Sie vor dem Parallelschalten jede Batterie einzeln auf 100 % und prüfen Sie, dass sie dieselbe Spannung haben (±0,1V). Sonst erfolgt der Ausgleich über einen hohen Strom zwischen den Batterien → Gefahr schmelzender Kabelschuhe.
3. **Kabel mit gleichem Querschnitt**: Hat eine Batterie ein längeres oder dünneres Kabel, entlädt sie sich weniger → dauerhaftes Ungleichgewicht.
4. **Eine Sicherung je Batterie**, nicht eine gemeinsame: Fällt eine Batterie aus, wird nur diese getrennt.
5. **Keine Änderung am INA226-Shunt**: Er bleibt am gemeinsamen Bus und sieht den **gesamten** Strom beider Batterien — genau das, was für den SoC gebraucht wird.

#### 📊 Summierte Kapazitäten und geschätzte Autonomien

Für einen typischen Aufbau (2× ReefWave 45 + 1× ReefRun 12000 + DC Skimmer + Pi):

| Konfiguration | Nutzbare Kapazität | Zielautonomie 24 h |
|---|---|---|
| 1× 60 Ah | 1228 Wh | erreichbar (geschätzt 32 h) |
| 2× 60 Ah | 2457 Wh | komfortabel (geschätzt über 60 h) |
| 3× 60 Ah | 3686 Wh | üppig (über 90 h) |

> ⚠️ Führen Sie den Assistenten `configure.py` nach dem Hinzufügen einer Batterie erneut aus, um die Gesamtkapazität in `config.json` zu aktualisieren. Die Szenarioberechnung berücksichtigt sie dann automatisch.

---

## ⚙️ Konfiguration

Der Assistent `configure.py` ist interaktiv und zweisprachig (FR/EN je nach Systemsprache). Er führt durch mehrere Schritte:

1. **Netzwerk** — Bestätigung der WLAN-SSID (aus NetworkManager gelesen)
2. **Erkennung der ReefBeat-Geräte** — automatischer Scan des Subnetzes, Auswahl der abzusichernden Geräte
3. **Ausfallerkennung** — Relais-GPIO (empfohlen) oder Stromüberwachung
4. **Batterie** — Kapazität des Packs (Ah)
5. **Überwachung** — INA226 (Pflicht, am I2C automatisch erkannt) + Victron BLE (optional)
6. **Backup-Modus** — zur Wahl stehen:
   - **Auto** (empfohlen): Sie legen eine Zielautonomie fest, der Assistent erkennt den Pi, fragt nach Nebenverbrauchern und berechnet die optimalen SoC-Stufen und Intensitäten
   - **Einfach**: eine einzige Backup-Geschwindigkeit für alles
7. **MQTT** — Verbindungseinstellungen für Home Assistant
8. **Push-Benachrichtigungen** — ntfy.sh-Topic + 4G-LTE-Ausweichweg (E3372h oder Tethering) + NAT-Gateway
   Danach die optionale **Überwachung des Poseidon-Modus**
9. **Geplanter Neustart** — automatischer Neustart des RPi per cron (im Batteriebetrieb übersprungen)
10. **Abfrageintervall**

Das Ergebnis wird in `config.json` gespeichert und lässt sich bei Bedarf von Hand bearbeiten.

---

## 🏠 Home Assistant

### Automatisch veröffentlichte Sensoren

Alle Sensoren erscheinen automatisch in HA, sobald die MQTT-Discovery-Konfigurationen veröffentlicht sind.

| Sensor | Beschreibung |
|---|---|
| `sensor.reef_battery_voltage` | Batteriespannung (V) |
| `sensor.reef_battery_current` | Strom (A, + = Entladung) |
| `sensor.reef_battery_power` | Leistung (W) |
| `sensor.reef_battery_soc` | Ladezustand (%) |
| `sensor.reef_battery_power_state` | mains / battery |
| `sensor.reef_battery_pump_intensity` | Mittlere Pumpenintensität (%) |
| `sensor.reef_battery_runtime` | Geschätzte Laufzeit (h) — zeigt immer „wenn der Strom jetzt ausfiele“ |
| `sensor.reef_battery_outage_duration` | Dauer des laufenden Ausfalls (min) |
| `sensor.reef_battery_network_mode` | client / rejoin / hotspot |
| `sensor.reef_battery_monitor_source` | ina226 |

**Wenn Victron BLE konfiguriert ist** (Stufe 3):

| Sensor | Beschreibung |
|---|---|
| `sensor.reef_battery_charger_voltage` | Ausgangsspannung des Ladegeräts (V) |
| `sensor.reef_battery_charger_current` | Ausgangsstrom des Ladegeräts (A) |
| `sensor.reef_battery_charger_state` | bulk / absorption / float / storage |
| `sensor.reef_battery_charger_error` | no_error / … |
| `sensor.reef_battery_charger_power` | Ausgangsleistung des Ladegeräts (W) |

**Stabile Markierungen.** Jeder der obigen Messsensoren trägt ein Attribut `reef_role` (`battery_power`, `battery_soc`, `power_state`, `runtime`, `charger_power`…): [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) und der Blueprint für den Batterietest finden die Entitäten darüber, sodass das Umbenennen einer Entität in Home Assistant nichts kaputt macht. Der Sensor für die Pumpenintensität trägt außerdem ein Attribut `controllers` mit den Pumpen, die dieser Dienst steuert (Gerätename, Hardware-ID und Kanal einer ReefRun-Pumpe): Die Karte zeigt diese Pumpen in ihrer Energieflussansicht und folgt der Liste, nachdem `configure.py` erneut ausgeführt und der Dienst neu gestartet wurde.

**Wenn 4G LTE konfiguriert ist** (Stufe 3):

| Sensor | Beschreibung |
|---|---|
| `sensor.reef_battery_lte_signal` | Signalstärke (dBm) |
| `sensor.reef_battery_lte_signal_quality` | Signalqualität (RSSI-Skala 0-31) |
| `sensor.reef_battery_lte_operator` | Name des Betreibers (z. B. Orange F) |
| `sensor.reef_battery_lte_network_type` | Netztyp (LTE/HSPA+/EDGE/GSM) |
| `sensor.reef_battery_lte_sim_status` | SIM-Status (ready/pin_required/absent) |
| `sensor.reef_battery_lte_connected` | Internet über 4G erreichbar (ON/OFF) |
| `sensor.reef_battery_lte_ip` | IP-Adresse der LTE-Schnittstelle |
| `sensor.reef_battery_lte_model` | Modemmodell |
| `sensor.reef_battery_lte_manufacturer` | Modemhersteller |
| `sensor.reef_battery_lte_firmware` | Firmware-Version des Modems |
| `sensor.reef_battery_lte_imei` | IMEI des Modems |

Die LTE-Sensoren werden alle 10 Minuten aktualisiert (einstellbar über `lte_monitor.check_interval_min` in `config.json`).

### MQTT-Puffer

Während eines Ausfalls sind HA und der MQTT-Broker fast immer nicht erreichbar (sie hängen an derselben Netzversorgung). Der Dienst schreibt alle Messwerte nach `/var/lib/reefbeat-energy-backup/mqtt/messages.jsonl` und sendet sie automatisch nach, sobald der Broker zurück ist → Sie erhalten die vollständige Kurve im Nachhinein, ohne Lücken.

Optionale Konfiguration in `config.json`:

```json
"mqtt": {
  "buffer_dir": "/var/lib/reefbeat-energy-backup/mqtt",
  "buffer_retention_days": 7
}
```

---

## 🔀 Netzwerk-Failover — vollständiger Ablauf

Wenn ein Stromausfall erkannt wird und der Heimrouter ausfällt, läuft Folgendes ab:

```
Power outage detected (relay GPIO, instant)
    │
    ▼  wait 30s (configurable, for router UPS to stabilize)
    │
    ├── Step 1: ping ReefBeat controllers via Ethernet (eth0)
    │       │
    │       ├── OK → Ethernet still works (all switches survived)
    │       │        → reduce pump intensity via eth0, done
    │       │
    │       └── FAIL → Ethernet down (a switch between RPi and router lost power)
    │
    ├── Step 2: scan Wi-Fi for home SSID
    │       │
    │       ├── FOUND → router is alive (on UPS) but a switch died
    │       │           → RPi connects to home Wi-Fi (wlan0)
    │       │           → controls ReefBeat via Wi-Fi
    │       │           → monitors: if Wi-Fi drops later → go to Step 3
    │       │
    │       └── NOT FOUND → router is already dead
    │                        → go to Step 3
    │
    └── Step 3: create mirror hotspot (same SSID + password on wlan0)
            │
            ├── ReefBeat devices auto-reconnect to RPi hotspot
            │    (they already know the SSID/password)
            │
            ├── RPi controls pumps locally via HTTP API
            │
            ├── If 4G modem (E3372h or USB tethering) is available:
            │       │
            │       ├── NAT enabled: hotspot (wlan0) → 4G (eth1/usb0)
            │       │
            │       ├── ReefBeat → Red Sea cloud → mobile app ✅
            │       │
            │       └── ntfy.sh notifications via 4G → your phone ✅
            │
            └── If no 4G:
                    └── Local control only (pumps managed, no internet)


    ⏳ During the outage, the system continuously monitors:
    │
    ├── Battery SoC → adjusts pump intensity (eco → survival → critical)
    ├── Wi-Fi availability → if home Wi-Fi reappears, switch back from hotspot
    └── 4G connectivity → route notifications and ReefBeat traffic


Power restored (relay GPIO, instant)
    │
    ├── Hotspot deactivated (if active), NAT rules cleaned
    │
    ├── RPi reconnects to Ethernet (eth0) when switches come back
    │    (automatic — Linux prioritizes eth0 over wlan0)
    │
    ├── ReefBeat devices reconnect to home router Wi-Fi
    │
    ├── Pump configuration restored to pre-outage nominal
    │
    ├── MQTT buffer replayed → HA gets the complete discharge curve
    │
    └── ntfy notification: "Power restored after Xh, SoC Y%"
```

---

## 📱 Push-Benachrichtigungen (ntfy.sh)

Erhalten Sie Alarme direkt auf Ihrem Telefon, ohne Home Assistant, über den kostenlosen Dienst [ntfy.sh](https://ntfy.sh).

**Einrichtung:**
1. Installieren Sie die ntfy-App ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [iOS](https://apps.apple.com/app/ntfy/id1625396347))
2. Abonnieren Sie Ihr Topic (im Assistenten konfiguriert)
3. Das ist alles — die Benachrichtigungen werden bei einem Stromausfall automatisch gesendet

**Gemeldete Ereignisse** (nur bei Ausfällen):
- ⚡ Stromausfall erkannt (mit SoC und geschätzter Laufzeit)
- ✅ Strom wieder da (mit Dauer des Ausfalls)
- 🟡🟠🔴 Wechsel der Pumpenstufe (Eco → Überleben → kritisch)
- 🚨 Batterie kritisch niedrig (wiederholte Alarme alle 60 s)
- 📡 Status des Netzwerk-Failovers

**Prioritäten:** Ausfall = `high` (Ton), kritisch = `urgent` (Daueralarm), Info = `default` (lautlos)

**Test von der Kommandozeile:**

```bash
python3 test_notif.py                     # Simple test
python3 test_notif.py --type outage       # Simulate power outage
python3 test_notif.py --type critical     # Simulate critical battery (alarm)
python3 test_notif.py --type restored     # Simulate power restored
python3 test_notif.py --lte              # Force send via 4G modem
python3 test_notif.py --message "Hello"   # Custom message
```

---

## 🔱 Überwachung des Poseidon-Modus

Der [Poseidon-Modus](https://github.com/Elwinmage/ha-reefbeat-component/blob/main/doc/de/poseidon.de.md#poseidon-modus) richtet Ihre ReefBeat-Geräte auf ein MQTT-Relay innerhalb von Home Assistant aus. Fällt dieses Relay aus, verlieren die Geräte die Red-Sea-Cloud. Dieser Dienst beobachtet das Relay von außen und schaltet die Geräte auf den Red-Sea-Broker zurück.

| Situation | Was geschieht |
|---|---|
| Das Relay antwortet und mindestens ein Gerät tauscht sich mit Red Sea aus | Nichts: hält die Liste der Geräte und ihre Schlüssel aktuell |
| Nichts im Poseidon-Modus | Nichts |
| Keine Antwort oder gar kein Verkehr | Benachrichtigt und prüft nach `retry_delay_min` erneut |
| Weiterhin Fehler, Red-Sea-Broker erreichbar | **Alle** Geräte zurück in den Normalmodus, danach eine Benachrichtigung, die sie nennt |
| Weiterhin Fehler, Red-Sea-Broker nicht erreichbar | Nichts, die Geräte bleiben unangetastet: Das Internet ist ausgefallen |
| Der Hotspot startet gleich | Zuerst alle Geräte zurück in den Normalmodus, ohne jede Prüfung: Am Hotspot erreichen sie das Relay nicht. Die Prüfungen pausieren, bis der Hotspot endet |

Ein Gerät in Wartung schaltet die anderen nie um: Es genügt, dass ein Gerät spricht. Schlimmstenfalls sind die Geräte etwa 20 Minuten nach einem Ausfall zurück, was Raum für einen Neustart von Home Assistant lässt. Die Überwachung schaltet nie in den Poseidon-Modus: Das tun Sie wieder aus Home Assistant, sobald es repariert ist.

### Einrichtung

`python3 configure.py` fragt danach, oder Sie bearbeiten `config.json`:

```json
"poseidon_watchdog": {
    "enabled": true,
    "host": "homeassistant.local",
    "port": 1884,
    "key": "the 16 characters of Poseidon",
    "check_interval_min": 5,
    "minutes": 10,
    "retry_delay_min": 10,
    "cache_file": "/var/lib/reefbeat-energy-backup/poseidon_watchdog.json"
}
```

`port` und `key` stammen aus *Poseidon > Konfigurieren > Poseidon-Einstellungen* in Home Assistant. Testen Sie sie mit:

```bash
python3 poseidon_watchdog.py --config config.json status
```

Starten Sie danach den Dienst neu. Der Cache enthält die Schlüssel Ihrer Geräte und wird daher nur für seinen Eigentümer lesbar geschrieben. `config.json` enthält den Schlüssel der Überwachung: Halten Sie die Datei privat.

> [!NOTE]
> Eine von einer älteren Version aktualisierte Installation benötigt das Paket `cryptography`: `pip3 install --break-system-packages cryptography`. Ohne es bleibt die Überwachung aus, und das Protokoll sagt es.

> [!NOTE]
> Nur die Geräte des Backups können dem Hotspot beitreten (MAC-Whitelist). Ein Gerät im Poseidon-Modus, das vor dessen Start nicht erreichbar ist und nicht in Ihrer Backup-Liste steht, bleibt am Relay, bis das Heimnetz zurück ist; die Benachrichtigung nennt es.

Um das Relay ohne die Energie-Backup-Hardware zu überwachen, führen Sie das Modul allein auf einem beliebigen Rechner mit Python und `cryptography` aus: `python3 poseidon_watchdog.py --config config.json run`.

---

## 🤖 Blueprint für den automatischen Batterietest

> **Nur mit Stufe 3 verfügbar** (Tongou-Leitungsschutzschalter erforderlich).

Dieser Home-Assistant-Blueprint löst regelmäßig einen **echten Entladetest** aus: Er schaltet den Netzschalter 40 Minuten lang aus, beobachtet die Entladekurve und vergleicht sie mit der vom Szenario berechneten Prognose.

### Funktionsweise

```
Scheduled date (e.g.: last Sunday of the month, every 3 months)
      │
      ▼
Is "user" detected at home?
      │
      ├─── No ──► Test silently cancelled
      │
      └─── Yes
              │
              ▼
        Actionable HA notification on phone
        "Run battery test for 40 min?"
        (no timeout: waits for explicit response)
              │
              ├─── Decline ──────────────► Cancelled
              │
              └─── Accept
                      │
                      ▼
              Breaker OFF
              Initial SoC / voltage / power saved
              Forecast computed (power × duration / capacity)
                      │
                      ▼
              Wait 40 min, OR immediate abort if voltage < threshold
              (service switches to battery mode,
               MQTT buffer records everything)
                      │
                      ▼
              Breaker ON
                      │
                      ▼
              3-axis analysis:
                📊 Forecast: actual SoC consumed vs prediction
                🔋 Voltage profile: final voltage in LFP plateau?
                ⏱  Extrapolated autonomy to 20% SoC
                      │
                      ▼
              Summary notification to phone + HA log
```

### Installation des Blueprints

1. Gehen Sie in Home Assistant zu **Einstellungen → Automationen & Szenen → Blueprints**
2. Klicken Sie auf **Blueprint importieren** (unten rechts)
3. Fügen Sie diese URL ein:
   ```
   https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/refs/heads/main/blueprints/reef_battery_test.yaml
   ```
4. Klicken Sie auf **Vorschau** und dann auf **Blueprint importieren**
5. Gehen Sie zu **Automationen → Automation erstellen → Aus Blueprint erstellen**
6. Wählen Sie **reefbeat⚡Backup — Battery Test**
7. Füllen Sie aus: Zeitplan, Person, Benachrichtigungsdienst, Schalter des Leitungsschutzschalters, Sensoren für SoC/Spannung/Leistung, Batteriekapazität, Testdauer, Toleranz, Notfall-Spannungsschwelle

### Wichtige Vorsichtsmaßnahmen

⚠️ **Führen Sie nie einen Test durch, wenn niemand zu Hause ist**: Ist die Batterie in schlechtem Zustand oder das Szenario falsch kalibriert, könnte der Test nach den 40 Minuten zum vollständigen Stillstand der Pumpen führen. Ein Mensch muss von Hand eingreifen können.

⚠️ **Erste Verwendung**: Führen Sie zuerst einen **manuellen** Test durch (den Schalter für 5-10 min von Hand umlegen), um zu prüfen, dass das ganze System richtig reagiert, bevor Sie automatische 40-Minuten-Tests planen.

⚠️ **Zeitpunkt**: Meiden Sie die Fütterungszeiten von Fischen und Korallen. Wählen Sie ein ruhiges Zeitfenster.

---

## 📁 Projektstruktur

```
install.sh                          Installer (curl | bash)
configure.py                        Interactive wizard
config.example.json                 Default template
config.json                         Your configuration (generated by wizard)
main.py                             Main service loop
monitor.py                          INA226 backend + Victron BLE auxiliary
outage.py                           Outage detection (relay GPIO)
hotspot.py                          3-level network failover
controller.py                       Pump control + outage orchestration
notifier.py                         Push notifications (ntfy.sh + 4G LTE)
lte_monitor.py                      LTE modem telemetry (MQTT sensors)
poseidon_watchdog.py                Poseidon relay watchdog (standalone module)
test_notif.py                       CLI notification tester
test_reefbeat.py                    CLI ReefBeat equipment tester
test_sim7600.py                     CLI SIM7600G-H 4G module tester
updater.py                          Self-update module (GitHub + HA update entity)
update.py                           CLI update tool
VERSION                             Current version number
mqtt_buffer.py                      MQTT buffer with replay
power_estimation.py                 Power tables + scenario builder
ble_scan.py                         Victron BLE scanner (used by wizard)
setup.py                            Dependency installer
docs/
  images/                           Component images for documentation
blueprints/
  reef_battery_test.yaml            HA battery test blueprint
```

---

## 🔧 Kommandozeilenwerkzeuge

| Befehl | Beschreibung |
|--------|--------------|
| `python3 configure.py` | Neu konfigurieren (den Assistenten erneut ausführen) |
| `python3 test_reefbeat.py` | Kommunikation mit den ReefBeat-Geräten testen |
| `python3 test_reefbeat.py --read` | Aktuellen Zustand aller Geräte lesen |
| `python3 test_reefbeat.py --test-all` | Vollständiger Testzyklus (lesen → ändern → prüfen → wiederherstellen) |
| `python3 test_sim7600.py` | 4G-Modul SIM7600G-H testen (seriell, SIM, Signal, Konnektivität) |
| `python3 test_notif.py` | Push-Benachrichtigungen testen |
| `python3 update.py` | Nach Updates suchen |
| `python3 update.py --install` | Verfügbares Update installieren |
| `python3 ble_scan.py` | Nach Victron-BLE-Geräten suchen |
| `python3 setup.py --check` | Abhängigkeiten und Hardware prüfen |

---

## ⏰ Geplanter Neustart

Der Assistent kann einen automatischen Neustart des RPi per cron einrichten, um langfristigen Stabilitätsproblemen vorzubeugen (Speicherlecks, Zombie-Prozesse). Der Neustart wird **automatisch übersprungen, wenn das System im Batteriebetrieb läuft** — vor dem Neustart wird der Relais-GPIO geprüft.

Konfigurationsbeispiel (über den Assistenten):
- Intervall: täglich (1-30 Tage einstellbar)
- Uhrzeit: 01:00 (beliebiges HH:MM)
- Cron-Job: `/etc/cron.d/reefbeat-reboot`
- Prüfskript: `/usr/local/bin/reefbeat-reboot-check.sh`

Um ihn von Hand zu deaktivieren:

```bash
sudo rm /etc/cron.d/reefbeat-reboot
```

---

## 🔄 Updates

### Aus Home Assistant

Eine `update`-Entität erscheint automatisch in HA (`update.reef_battery_update`). Sie zeigt die aktuelle und die neueste Version, mit einer Schaltfläche **Installieren**, wenn ein Update verfügbar ist — wie bei jedem HA-Add-on.

Der Dienst prüft GitHub alle 6 Stunden (einstellbar). Nach einem Klick auf „Installieren“ wird das Update heruntergeladen, config.json gesichert, und der Dienst startet automatisch neu.

### Von der Kommandozeile

```bash
cd ~/scripts/reefbeatEnergyBackup

# Check for updates
python3 update.py

# Install update
python3 update.py --install

# Force reinstall
python3 update.py --force

# Show current version
python3 update.py --version
```

---

## 🔌 Power Flow Card Plus (optionales Dashboard)

> [!TIP]
> [ha-reef-card](https://github.com/Elwinmage/ha-reef-card/blob/main/doc/de/energybackup.de.md#notstromversorgung) zeichnet diese Ansicht von selbst: kein YAML, kein Template-Sensor. Die manuelle Einrichtung unten ist nur für ein eigenes Dashboard nützlich.

<p align="center">
  <img src="docs/images/power-flow-card.png" alt="Powerflow Card center">
</p>

Sie können die Energieflüsse des Batteriesystems in einem Home-Assistant-Dashboard mit [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) darstellen (*Einstellungen > Marketplace*).

Die Karte zeigt in Echtzeit die Energieflüsse zwischen dem Netz (mains), der Batterie und den einzelnen Pumpen (ReefWave-Strömungspumpen, ReefRun-Rückförderpumpe, DC Skimmer), mit dynamischen Symbolen, die sich je nach Pumpenzustand ändern.

> 💡 **Mit [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) muss nichts von dem Folgenden von Hand geschrieben werden.** Wählen Sie in der Karte das Gerät `Reef Battery Backup`: Sie findet die Sensoren des Dienstes und Ihre Pumpen und konfiguriert Power Flow Card Plus von selbst (Power Flow Card Plus muss dennoch installiert sein; die Karte verlinkt darauf, wenn sie fehlt). Die manuelle Konfiguration unten ist für ein Dashboard ohne ha-reef-card.

#### Template-Sensoren für die Pumpenknoten

Fügen Sie diese Template-Sensoren Ihrer `configuration.yaml` hinzu, um die Pumpengeschwindigkeiten für die Power Flow Card zusammenzufassen. Passen Sie die Entitäts-IDs an Ihre Geräte an:

```yaml
template:
  - sensor:
      # The icon is NOT defined here because
      # `power-flow-card-plus` doesn't read the entity icon; it will
      # be injected dynamically at card level by
      # `config-template-card` (see below). Adapt entity IDs.
      - name: "RSWave Gyre 1 Speed"
        unique_id: rswave_gyre1_speed
        unit_of_measurement: "%"
        state: >
          {% set f = states('sensor.rswave45_<your_wave1_id>_intensite_marche_avant') | float(0) %}
          {% set r = states('sensor.rswave45_<your_wave1_id>_intensite_marche_arriere') | float(0) %}
          {{ [f, r] | max | round(0) }}
        attributes:
          direction: >
            {% set f = states('sensor.rswave45_<your_wave1_id>_intensite_marche_avant') | float(0) %}
            {% set r = states('sensor.rswave45_<your_wave1_id>_intensite_marche_arriere') | float(0) %}
            {% if f > 0 %}→ fwd{% elif r > 0 %}← rev{% else %}■{% endif %}

      - name: "RSWave Gyre 2 Speed"
        unique_id: rswave_gyre2_speed
        unit_of_measurement: "%"
        state: >
          {% set f = states('sensor.rswave45_<your_wave2_id>_intensite_marche_avant') | float(0) %}
          {% set r = states('sensor.rswave45_<your_wave2_id>_intensite_marche_arriere') | float(0) %}
          {{ [f, r] | max | round(0) }}
        attributes:
          direction: >
            {% set f = states('sensor.rswave45_<your_wave2_id>_intensite_marche_avant') | float(0) %}
            {% set r = states('sensor.rswave45_<your_wave2_id>_intensite_marche_arriere') | float(0) %}
            {% if f > 0 %}→ fwd{% elif r > 0 %}← rev{% else %}■{% endif %}
```

#### Dynamische Symbole über `config-template-card`

`power-flow-card-plus` unterstützt nur ein statisches Symbol pro `individual`-Knoten ([Diskussion Nr. 355](https://github.com/flixlix/power-flow-card-plus/discussions/355)). Um die Symbole je nach Pumpenzustand zu wechseln (`redsea:gyre-off/min/med/max`, `redsea:pump-on/off`, `redsea:skimmer-on/off`), umhüllen Sie die Karte mit [`config-template-card`](https://github.com/iantrich/config-template-card) (*Einstellungen > Marketplace*): Die Hülle wertet die `${...}`-Variablen neu aus, sobald eine aufgeführte Entität ihren Zustand ändert, und reicht die fertige Konfiguration an die innere Karte weiter.

Vollständiges funktionierendes Beispiel (passen Sie die Entitäts-IDs an Ihre Geräte an):

```yaml
type: custom:config-template-card
variables:
  GYRE1_ICON: |
    (() => {
      const v = Math.max(
        parseFloat(states['sensor.rswave45_<your_wave1_id>_intensite_marche_avant'].state) || 0,
        parseFloat(states['sensor.rswave45_<your_wave1_id>_intensite_marche_arriere'].state) || 0
      );
      if (v <= 0) return 'redsea:gyre-off';
      if (v < 35) return 'redsea:gyre-min';
      if (v < 70) return 'redsea:gyre-med';
      return 'redsea:gyre-max';
    })()
  GYRE2_ICON: |
    (() => {
      const v = Math.max(
        parseFloat(states['sensor.rswave45_<your_wave2_id>_intensite_marche_avant'].state) || 0,
        parseFloat(states['sensor.rswave45_<your_wave2_id>_intensite_marche_arriere'].state) || 0
      );
      if (v <= 0) return 'redsea:gyre-off';
      if (v < 35) return 'redsea:gyre-min';
      if (v < 70) return 'redsea:gyre-med';
      return 'redsea:gyre-max';
    })()
  PUMP_ICON: |
    parseFloat(states['number.rsrun_<your_pump_id>_pump_1_vitesse'].state) > 0
      ? 'redsea:pump-on' : 'redsea:pump-off'
  SKIMMER_ICON: |
    parseFloat(states['number.rsrun_<your_pump_id>_pump_2_vitesse'].state) > 0
      ? 'redsea:skimmer-on' : 'redsea:skimmer-off'
entities:
  - sensor.rswave45_<your_wave1_id>_intensite_marche_avant
  - sensor.rswave45_<your_wave1_id>_intensite_marche_arriere
  - sensor.rswave45_<your_wave2_id>_intensite_marche_avant
  - sensor.rswave45_<your_wave2_id>_intensite_marche_arriere
  - number.rsrun_<your_pump_id>_pump_1_vitesse
  - number.rsrun_<your_pump_id>_pump_2_vitesse
card:
  type: custom:power-flow-card-plus
  title: Reef Battery Backup
  entities:
    battery:
      entity: sensor.reef_battery_backup_puissance
      state_of_charge: sensor.reef_battery_backup_soc_batterie
      name: LiFePO4 Battery
      icon: mdi:battery
      color:
        consumption: "#4caf50"
        production: "#ff9800"
      display_state: two_way
      show_state_of_charge: true
      state_of_charge_unit: "%"
      state_of_charge_decimals: 0
    home:
      entity: sensor.reef_battery_backup_energie_consommee
      name: Aquarium
      icon: mdi:fishbowl-outline
      color_value: true
    grid:
      # A power in W (Victron charger): not the charger voltage
      entity: sensor.reef_battery_backup_puissance_chargeur
      name: Mains
      icon: mdi:transmission-tower
      color_value: true
      display_state: one_way
      power_outage:
        entity: sensor.reef_battery_backup_etat_secteur
        state_alert: battery
        label_alert: Outage
    individual:
      - entity: sensor.rswave_gyre_1_speed
        name: Gyre 1
        color: "#00bcd4"
        icon: ${GYRE1_ICON}
        unit_of_measurement: "%"
        display_zero: true
        secondary_info:
          template: |
            {{ state_attr('sensor.rswave_gyre_1_speed', 'direction') }}
      - entity: sensor.rswave_gyre_2_speed
        name: Gyre 2
        icon: ${GYRE2_ICON}
        color: "#00bcd4"
        unit_of_measurement: "%"
        display_zero: true
        secondary_info:
          template: |
            {{ state_attr('sensor.rswave_gyre_2_speed', 'direction') }}
      - entity: number.rsrun_<your_pump_id>_pump_1_vitesse
        name: Return pump
        icon: ${PUMP_ICON}
        color: "#2196f3"
        unit_of_measurement: "%"
        display_zero: true
      - entity: number.rsrun_<your_pump_id>_pump_2_vitesse
        name: Skimmer
        icon: ${SKIMMER_ICON}
        color: "#ff2030"
        unit_of_measurement: "%"
        display_zero: true
  clickable_entities: true
  display_zero_lines:
    mode: show
    transparency: 50
  use_new_flow_rate_model: true
  # Every load runs through the battery (Power Flow Card Plus >= 0.5.0)
  topology: battery_hub
```

Anmerkungen zu den Werten:

- **Batterie**: `sensor.reef_battery_backup_puissance` ist positiv, solange sich die Batterie entlädt — genau das erwartet Power Flow Card Plus von einer einzelnen Batterie-Entität. Setzen Sie **nicht** `invert_state: true`: Laden und Entladen würden vertauscht, und der Aquariumknoten bliebe während eines Ausfalls bei 0 W.
- **Netz**: Die Entität `grid` muss eine Leistung in W sein. `sensor.reef_battery_backup_puissance_chargeur` gibt es nur mit einem Victron-Ladegerät (Stufe 3); ohne es lassen Sie den Block `grid` weg. Das Ladegerät speist sowohl die Batterie als auch die Pumpen, daher zeigt die Karte am Aquariumknoten `Ladegerätleistung − Batterieladung`.
- **Topologie** (Power Flow Card Plus 0.5.0 und neuer): `topology: battery_hub` entspricht der Verdrahtung dieses Backups, bei dem die Batterie am Bus zwischen Ladegerät und Pumpen sitzt (eine Gleichstrom-USV: Jeder Verbraucher läuft über die Batterie). Die Karte zeichnet dann Netz → Batterie → Aquarium und nie eine Leitung Netz → Aquarium an der Batterie vorbei. Ältere Versionen ignorieren die Option und zeichnen das `standard`-Layout. Verwenden Sie nicht `isolated_battery`: Es entfernt die Leitung Netz ↔ Batterie, also genau die, die das Ladegerät nutzt.
- **Aquarium**: Den Wert des Knotens `home` berechnet die Karte. Seine `entity` (der Zähler der verbrauchten Energie) ist nur das, was ein Klick auf den Knoten öffnet.
- **ReefRun-Pumpen**: Die `number`-Entitäten der Geschwindigkeit werden direkt verwendet, für sie ist kein Template-Sensor nötig.

> 💡 Die Symbole `redsea:gyre-*`, `redsea:pump-*` und `redsea:skimmer-*` stammen aus dem benutzerdefinierten Symbolpaket von [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component).

---

## ⚠️ Wichtig: ReefWave und Cloud-Synchronisierung

> **ReefWave-Geräte sind „Cloud-Slaves“** — sie sind die einzigen ReefBeat-Geräte, die von der Red-Sea-Cloud und nicht lokal gesteuert werden.

Wenn reefbeat⚡Backup das Wellenprogramm einer ReefWave während eines Ausfalls ändert (Intensität senken, auf gleichmäßige Strömung umschalten), nutzt es die **lokale HTTP-API**, die einwandfrei funktioniert — das Gerät ändert sein Verhalten sofort.

Allerdings **wissen die Red-Sea-Cloud und die Mobil-App nichts von dieser Änderung**. Die Cloud glaubt weiterhin, die ReefWave fahre ihren ursprünglichen Zeitplan. Das bedeutet:

**Während eines Ausfalls:**
- ✅ Die ReefWave läuft physisch mit der reduzierten Intensität (die lokale API funktioniert)
- ✅ Home Assistant sieht den richtigen Zustand (liest direkt vom Gerät)
- ⚠️ Die ReefBeat-Mobil-App zeigt den alten Zeitplan (liest aus der Cloud)

**Wenn der Strom zurückkehrt:**
- ✅ reefbeat⚡Backup stellt das ursprüngliche Wellenprogramm aus seinem Snapshot wieder her
- ✅ Gerät, Home Assistant und Mobil-App sind wieder synchron
- ✅ Kein manuelles Eingreifen nötig

**In der Praxis** ist das kein Problem: Während eines Ausfalls verwalten Sie ohnehin keine Wellenprogramme in der App. Wichtig ist, dass die Pumpen physisch mit der richtigen Intensität laufen und dass alles korrekt wiederhergestellt wird, wenn der Strom zurückkehrt.

> 💡 Diese Einschränkung betrifft nur die ReefWave. Die ReefRun (Rückförderpumpen, Skimmer) werden lokal gesteuert und bleiben jederzeit mit der App synchron.

---

## 🐛 Fehlerbehebung

Häufige Probleme:

- `Failed to add edge detection` → installieren Sie `python3-rpi-lgpio`
- Der INA226 liest `0.000A` → prüfen Sie, dass der Shunt in Reihe verdrahtet ist
- Victron `'Scanner' has no attribute 'scan'` → inkompatible Version von `victron-ble`
- Sensoren der MQTT-Discovery fehlen → prüfen Sie die Zugangsdaten und `base_topic`
- `runtime_h` zeigt `-1.0` → auf die neueste Version aktualisieren (behoben)

---

## 📜 Lizenz

MIT
