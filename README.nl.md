# reefbeat⚡Backup

> Onderdeel van het [**ReefTech-projectecosysteem**](https://elwinmage.github.io/reeftank/)
>
> <a href="https://elwinmage.github.io/elwintech/nl/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> ReefTech is het aquariumdeel van [**ElwinTech**](https://elwinmage.github.io/elwintech/nl/) — het hele huis in Home Assistant, met zijn geanimeerde 3D-weergave.
<p align="center">
  <img src="icon.png"  width="50%"/>
</p>

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

# Supported Languages: [<img src="https://flagicons.lipis.dev/flags/4x3/gb.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.md) [<img src="https://flagicons.lipis.dev/flags/4x3/fr.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.fr.md) [<img src="https://flagicons.lipis.dev/flags/4x3/de.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.de.md) [<img src="https://flagicons.lipis.dev/flags/4x3/es.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.es.md) [<img src="https://flagicons.lipis.dev/flags/4x3/it.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.it.md) [<img src="https://flagicons.lipis.dev/flags/4x3/nl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.nl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pt.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pt.md)

---
Zelfstandig systeem voor de bewaking en het beheer van een noodbatterij voor Red Sea-rifaquaria (ReefWave, ReefRun, DC Skimmer, DC Pump).

<!-- ecosystem:start -->

## Verwante projecten

De ReefTech-projecten grijpen in elkaar: de integraties brengen uw apparatuur in Home Assistant, de kaart toont en bedient ze, en de back-up houdt alles draaiend tijdens een stroomuitval. Elk werkt ook op zichzelf.

<p align="center"><a href="https://elwinmage.github.io/reeftank/"><img src="https://raw.githubusercontent.com/Elwinmage/reeftank/main/assets/flower/ecosystem-flower.png" width="480" alt="ReefTech project ecosystem" /></a></p>

<table>
  <tr>
    <th width="100px"></th>
    <th>Project</th>
    <th>Rol</th>
    <th>Werkt samen met</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/main/icon.png" width="64" alt="ha-reefbeat-component" /></td>
    <td>🐠<br /><a href="https://github.com/Elwinmage/ha-reefbeat-component"><b>ha-reefbeat-component</b></a></td>
    <td>Red Sea ReefBeat-apparaten, lokaal aangestuurd zonder cloud: ReefATO+, ReefControl, ReefControl-Power, ReefDose, ReefLed, ReefMat, ReefRun en ReefWave.<br />blueprint met meldingen voor afwijkende modi, kalibraties en lage accu. <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/refs/heads/main/blueprints/automation/redsea_alerts.en.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled." /></a></td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-aquamedic-component/main/icon.png" width="64" alt="ha-aquamedic-component" /></td>
    <td>🌊<br /><a href="https://github.com/Elwinmage/ha-aquamedic-component"><b>ha-aquamedic-component</b></a></td>
    <td>Aqua Medic-pompen via de Gizwits-cloud-API: EcoDrift- en SmartDrift-stromingspompen, DC Runner opvoer- en afschuimerpompen, Reefdoser EVO 1, EVO 3 en EVO 5 doseerpompen.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-vson-component/main/icon.png" width="64" alt="ha-vson-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-vson-component"><b>ha-vson-component</b></a></td>
    <td>VSON automatische voederautomaten via de VSON-cloud-API: de WP8621-voederautomaat (voeren, accu, waarschuwing bij weinig voer) en generieke detectie van elk ander VSON-apparaat. De WP8621 kan ook volledig lokaal draaien op ESPHome.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-maintenance-component/main/icon.png" width="64" alt="ha-reef-maintenance-component" /></td>
    <td>🐙<br /><a href="https://github.com/Elwinmage/ha-reef-maintenance-component"><b>ha-reef-maintenance-component</b></a></td>
    <td>Schoonmaak- en slijtageopvolging voor apparatuur die Home Assistant niet kan uitlezen: stromingspompen, opvoerpompen, eiwitafschuimers, reactoren, alles wat u met de hand onderhoudt.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-card/main/icon.png" width="64" alt="ha-reef-card" /></td>
    <td>🪸<br /><a href="https://github.com/Elwinmage/ha-reef-card"><b>ha-reef-card</b></a></td>
    <td>Interactieve grafische weergave van elk apparaat op uw dashboard, en de enige manier om geavanceerde schema's te bewerken. Leest de drie integraties via het gedeelde <code>reef_role</code>-contract, zonder configuratie aan de kaartzijde. Tekent ook de energiestromen van reefbeatEnergyBackup. De aquariumkaart brengt uw bak tot leven met ha-reeftank-component.</td>
    <td>alle vier de integraties, en ha-reeftank-component voor het aquarium</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reeftank-component/main/icon.png" width="64" alt="ha-reeftank-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-reeftank-component"><b>ha-reeftank-component</b></a></td>
    <td>Een levend beeld van uw bak op het dashboard: uw foto, verlicht door uw echte lampen, met geanimeerde vissen en koralen, en uw apparaten en entiteiten erop. Bewaart de aquaria en hun bezetting, legt de voederingen vast.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reeftank-catalog/main/icon.png" width="64" alt="reeftank-catalog" /></td>
    <td>🐡<br /><a href="https://github.com/Elwinmage/reeftank-catalog"><b>reeftank-catalog</b></a></td>
    <td>Vissen, koralen en texturen van de aquariumkaart, gedownload en bijgehouden door ha-reeftank-component.</td>
    <td>ha-reeftank-component</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reef-colorimeter/main/icon.png" width="64" alt="reef-colorimeter" /></td>
    <td>🧪<br /><a href="https://github.com/Elwinmage/reef-colorimeter"><b>reef-colorimeter</b></a></td>
    <td>🚧 <b>In ontwikkeling.</b> Een 3D-geprinte kamer en een ESP32-S3-camera die colorimetrische watertests (nitraat, nitriet, jodium…) lezen in plaats van het oog, zelfstandig of vanuit Home Assistant. Waarden vastgelegd in ha-reeftank-component, met hun trend en de dosis die een ReefDose, Reefdoser EVO of Chihiros-pomp in geassisteerd doseren ervan voorstelt, toegepast na uw ja.</td>
    <td>ha-reeftank-component, en ha-reefbeat-component of ha-aquamedic-component voor geassisteerd doseren (Red Sea, Aqua Medic)</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reef-co2-scrubber/main/icon.png" width="64" alt="reef-co2-scrubber" /></td>
    <td>🫧<br /><a href="https://github.com/Elwinmage/reef-co2-scrubber"><b>reef-co2-scrubber</b></a></td>
    <td>🚧 <b>In ontwikkeling.</b> Een 3D-geprinte CO₂-scrubber met recirculatie (natronkalk): de lucht uit de beker van de afschuimer gaat weer door de natronkalk in plaats van de kamer in. Met een waterafscheider en opvolging in Home Assistant: verbruik van de natronkalk gezien door een camera, luchtstroom en niveau van de afscheider, een eigen Lovelace-kaart en een blueprint voor de drie meldingen.</td>
    <td>zelfstandig: de Lovelace-kaart en de blueprint zitten erbij</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-blueprints/main/icon.png" width="64" alt="ha-reef-blueprints" /></td>
    <td>🐬<br /><a href="https://github.com/Elwinmage/ha-reef-blueprints"><b>ha-reef-blueprints</b></a></td>
    <td>Automatiserings-blueprints voor het hele ecosysteem: achterstallig onderhoud gevonden via het <code>reef_role</code>-contract, apparaten die onbereikbaar zijn geworden, een periodieke verwarmertest en relaisbewaking. Acht talen.</td>
    <td>alle vier de integraties</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/icon.png" width="64" alt="reefbeatEnergyBackup" /></td>
    <td>⚡<br /><b>reefbeatEnergyBackup</b><br /><i>(deze repository)</i></td>
    <td>Accuback-up bij stroomuitval. Een 24V LiFePO₄-pakket aangestuurd door een Raspberry Pi, met de pompsnelheid die geleidelijk zakt met de laadtoestand.</td>
    <td>zelfstandig, of samen met ha-reefbeat-component en ha-reef-card</td>
  </tr>
</table>

Alles staat samen gedocumenteerd op de [ReefTech-projectpagina](https://elwinmage.github.io/reeftank/).

<!-- ecosystem:end -->

## ⚡ Functies

- **Batterijbewaking** via INA226 (I2C, primair) + Victron BLE (optionele aanvulling voor de status van de lader)
- **Onmiddellijke detectie van stroomuitval** via een 230 V-relais op een GPIO
- **Geleidelijke terugregeling van de pompen** — niveaus op basis van de SoC, automatisch berekend uit een gewenste autonomie
- **Regeling per apparaat** — elke ReefWave / ReefRun / Skimmer krijgt per niveau een eigen intensiteit
- **Netwerkfailover in 3 niveaus** — gewone wifi → opnieuw verbinden → zelfstandige hotspot
- **Pushmeldingen** — via [ntfy.sh](https://ntfy.sh) (gratis, geen account) + 4G LTE als uitwijk
- **4G-internetgateway** — wanneer de hotspot actief is, wordt het ReefBeat-verkeer via 4G geleid, zodat de mobiele Red Sea-app blijft werken
- **Home Assistant-integratie** — MQTT-autodiscovery (10 sensoren + lader bij Victron)
- **MQTT-buffer met nazending** — gegevens van een HA-storing gaan nooit verloren
- **Automatische detectie** — doorzoekt uw netwerk tijdens de configuratie op ReefBeat-apparaten
- **Bewaking van de Poseidon-modus** — houdt het MQTT-relay van [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) in het oog en zet de apparaten terug in de normale modus wanneer het uitvalt
- **Automatische updates** — controleert GitHub op nieuwe versies, update-entiteit in HA met de knop „Installeren”
- **Geplande herstart** — automatische herstart van de RPi via cron, overgeslagen bij werking op batterij
- **Tweetalig** — interface FR/EN volgens de systeemtaal

## 📋 Inhoud

- [Snelle installatie](#-snelle-installatie)
- [Opbouwniveaus van de hardware](#-opbouwniveaus-van-de-hardware)
  - [Niveau 1 — Basisopstelling](#niveau-1--basisopstelling)
  - [Niveau 2 — Normale opstelling (aanbevolen)](#niveau-2--normale-opstelling-aanbevolen)
  - [Niveau 3 — Geavanceerde opstelling](#niveau-3--geavanceerde-opstelling)
  - [De autonomie vergroten](#de-autonomie-vergroten)
- [Configuratie](#️-configuratie)
- [Home Assistant](#-home-assistant)
- [Blueprint voor de batterijtest](#-blueprint-voor-de-automatische-batterijtest)
- [Pushmeldingen](#-pushmeldingen-ntfysh)
- [Bewaking van de Poseidon-modus](#-bewaking-van-de-poseidon-modus)
- [Projectstructuur](#-projectstructuur)
- [Problemen oplossen](#-problemen-oplossen)

---

## 🚀 Snelle installatie

```bash
curl -sL https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/install.sh | sudo bash
```

Het installatieprogramma:

1. Downloadt de nieuwste versie
2. Schakelt zo nodig I2C in op de Pi (`raspi-config nonint do_i2c 0`)
3. Installeert `python3-rpi-lgpio` (compatibel met Pi 5 / kernel 6.6+) en de Python-afhankelijkheden
4. Start de interactieve wizard, die:
   - het netwerk doorzoekt op ReefBeat-apparaten
   - de wifi-SSID en de MAC-adressen van uw apparaten ophaalt
   - het model van uw Raspberry Pi automatisch herkent
   - de SoC-niveaus berekent uit een **gewenste autonomie** (12 u, 24 u…)
   - de batterij, de INA226-bewaking + optioneel Victron en MQTT configureert
5. Installeert en activeert de systemd-service
6. Start de service desgewenst meteen

## 🔄 Beheer van de service

Het installatieprogramma maakt een systemd-service met de naam `reefbeat-energy-backup` aan:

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

Om op elk moment opnieuw te configureren:

```bash
python3 ~/scripts/reefbeatEnergyBackup/configure.py
sudo systemctl restart reefbeat-energy-backup
```

---

## 🔧 Opbouwniveaus van de hardware

Het systeem wordt in drie niveaus opgebouwd, die elk functies toevoegen. U kunt met niveau 1 beginnen en stap voor stap uitbreiden.

### Niveau 1 — Basisopstelling

<p align="center">
  <img src="docs/images/level1.png" alt="level1">
</p>

> **Doel**: de pompen bij stroomuitval op batterij laten draaien, zonder bewaking of automatisering.

#### 📦 Hardware

| Onderdeel | Voorgesteld model | Richtprijs |
|---|---|---|
| ![Battery](docs/images/batterie.png) **LiFePO₄-batterij 24V 60Ah** *(lader 24V/5A inbegrepen)* | [Kepworth 24V 60Ah](https://www.amazon.fr/dp/B0F3X3LB9K) | ~260 € |
| ![Jack connector](docs/images/jack.png) **Jackadapter voor ReefWave** | Jackconnector 5,5 × 2,1 mm naar losse draden | ~5 € |
| ![RSRun connector](docs/images/rsrun.png) **4-polige IP68-connector voor ReefRun/Skimmer** | [4-polige IP68-connector](https://fr.aliexpress.com/item/1005009386771716.html) | ~5 € |
| Bekabeling (2,5 mm² rood/zwart, kabelschoenen, krimpkous, zekering van 15A) | — | ~20 € |

**Budget niveau 1: ~290 €**

> 🔊 **Opmerking over het geluid**: de lader die bij de Kepworth-batterij wordt geleverd, heeft een actieve koelventilator die vrij luid is. Wilt u hem dicht bij een leefruimte plaatsen, zet hem dan verder weg (wasplaats, garage) of ga rechtstreeks naar [niveau 3](#niveau-3--geavanceerde-opstelling) met de Victron Blue Smart-lader, die veel stiller is (passieve koeling bij lage laadstroom).

#### 🔌 Bedradingsschema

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

#### 📝 Hoe het werkt

Het principe: **de batterij staat in serie tussen de lader en de verbruikers**. De lader (inbegrepen bij de Kepworth-batterij) houdt haar voortdurend vol in druppellading (float), en de batterij neemt de voeding automatisch over wanneer het net wegvalt — zonder omschakelaar of tussenliggende elektronica.

- **ReefWave**: gebruiken de **jackconnector 5,5 × 2,1 mm** (plus in het midden)
- **ReefRun en DC Skimmer**: gebruiken de **waterdichte 4-polige IP68-connector** (de pomp heeft haar eigen regelaar, ongeregelde 24V is prima)
- De meegeleverde lader blijft altijd aangesloten: hij schakelt automatisch over op druppellading zodra de batterij vol is

#### 🔌 Handleiding voor het maken van de kabels

##### ReefWave — jack 5,5 × 2,1 mm

<p align="center">
  <img src="docs/images/jack-polarity.png" alt="Jack polarity +24V center" width="200">
</p>

| Pin | Aansluiting |
|-----|-------------|
| **Middenpen** (binnen) | **+24V** |
| **Buitenhuls** | **GND (−)** |

Standaardpolariteit met de plus in het midden. Soldeer of krimp een rode draad van 2,5 mm² op de middenpen en een zwarte draad op de huls.

##### ReefRun / DC Skimmer — 4-polige IP68-connector

<p align="center">
  <img src="docs/images/rsrun-pinout.png" alt="IP68 4-pin connector pinout" width="300">
</p>

| Pin | Kleur | Aansluiting |
|-----|-------|-------------|
| **1** (rood) | Rood | **+24V** |
| **2** (rood) | Rood | **+24V** |
| **3** (wit) | Zwart | **GND (−)** |
| **4** (wit) | Zwart | **GND (−)** |

> ⚠️ **Belangrijk onderscheid:**
>
> - **DC Skimmer** (één motor): u hoeft alleen de **pinnen 1 en 3** te bedraden (+24V en GND). De pinnen 2 en 4 mogen onaangesloten blijven.
> - **Opvoerpomp (ReefRun)**: u **moet alle 4 de pinnen bedraden** — pinnen 1+2 voor +24V, pinnen 3+4 voor GND. De opvoerpomp trekt meer stroom en gebruikt beide pinparen om de belasting te verdelen. Slechts 2 pinnen bedraden kan de connector oververhitten.

> 🔴 **KRITIEK — controleer met een multimeter voordat u op de batterij aansluit!**
>
> 1. Zet de multimeter op **gelijkspanning**
> 2. Houd de meetpennen op pin 1 (+) en pin 3 (−) van de afgewerkte kabel
> 3. Sluit even aan op de batterij
> 4. Controleer dat u **+24V tot +28V** afleest (niet negatief!)
> 5. Een omgekeerde polariteit **vernielt** de ReefBeat-controller onmiddellijk
>
> **Controleer elke kabel twee keer vóór het eerste gebruik. Er is geen tweede kans.**

> ⚠️ **Veiligheid**: een **zekering van 15A** op de pluspool van de batterij, vlak na de batterij, is verplicht. Die waarde past bij de belastbaarheid van de 2,5 mm²-kabel (max. ~16A) en laat ruim marge tegenover het typische piekverbruik van ~9A (2× ReefWave 45 + ReefRun 12000 + Skimmer + Pi). Bij een kortsluiting aan de kant van de verbruikers is dat wat de batterij (en uw huis) redt.

> 🔧 **Probleem met de beker-vol-sensor van de DC Skimmer**: bij voeding uit de LiFePO₄-batterij (26-27V in plaats van de oorspronkelijke 24V) wordt de **beker-vol-sensor van de afschuimer onbetrouwbaar** — hij geeft valse „beker vol”-alarmen, zelfs na een herkalibratie. Dat is een hardwarebeperking van de sonde bij hogere spanning.
>
> **Aanbevolen oplossing**: plaats een [DC-DC-buckconverter LM2596](https://www.amazon.fr/dp/B0FLYNNNW) (~2€) tussen de batterijbus en alleen de afschuimer, afgeregeld op 24,0V uitgangsspanning.
>
> <p align="center">
>   <img src="docs/images/lm2596.png" alt="LM2596 DC-DC buck converter" width="200">
> </p>
>
> Sluit hem aan op de IP68-connector van de afschuimer (alleen pinnen 1+3). Kalibreer de bekersensor daarna opnieuw via de ReefBeat-app, de integratie [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) of de [ha-reef-card](https://github.com/Elwinmage/ha-reef-card). De ReefWave en de ReefRun blijven rechtstreeks op de batterij aangesloten — zij werken prima op 26-27V.

#### ✅ Wat u krijgt

- Ononderbroken voeding bij stroomuitval (autonomie ~6-12 u naargelang uw pompen)
- Geen tussenkomst nodig wanneer de stroom uitvalt
- Geen bewaking, geen terugregeling: de pompen draaien op 100 % tot de batterij leeg is

#### ❌ Beperkingen

- Geen zicht op de toestand van de batterij
- Geen terugregeling: de batterij raakt snel leeg en alles valt in één keer uit
- Risico op herhaalde diepe ontlading → versnelde veroudering

---

### Niveau 2 — Normale opstelling *(aanbevolen)*


<p align="center">
  <img src="docs/images/level2.png" alt="level2">
</p>

> **Doel**: realtimebewaking van de batterij, automatische detectie van stroomuitval en geleidelijke terugregeling van de pompen volgens de SoC toevoegen. Dit is het **aanbevolen** niveau voor een permanente installatie.

#### 📦 Extra hardware (boven op niveau 1)

| Onderdeel | Voorgesteld model | Richtprijs |
|---|---|---|
| ![INA226](docs/images/ina226.png) **INA226-module 0-36V/20A** (shunt van 2 mΩ aan boord) | [Fasizi INA226 20A](https://www.amazon.fr/dp/B0B7MYYT2V) | ~14 € |
| ![Pi](docs/images/rpi.png) **Raspberry Pi 3 B+** (of nieuwer) | [Pi 3 B+ 1GB bij Kubii](https://www.kubii.com/fr/cartes-nano-ordinateurs/2119-raspberry-pi-3-modele-b-1-gb-kubii-5056561800318.html) | ~40 € |
| microSD 16 GB klasse 10 + USB-voeding voor de Pi | — | ~15 € |
| DC-DC-converter 24V → 5V 3A voor de Pi | Buckregelaar | ~8 € |
| ![Finder](docs/images/finder.png) **Relais Finder 40.61.8.230.4000** (spoel 230V, 1 NO/NC) | [Finder 40.61](https://www.amazon.fr/dp/B003A611AE) | ~12 € |
| ![Support](docs/images/support.png) **DIN-voet Finder 95.95.3** | [Finder 95.95.3](https://www.amazon.fr/dp/B0018L99AC) | ~8 € |
| DIN-rail 35 mm (10 cm) + kleine elektriciteitskast | — | ~15 € |

**Extra budget: ~112 €** — **Totaalbudget niveau 2: ~402 €**

#### 🔌 Bedradingsschema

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

#### 📝 Details van de bedrading

**Bedrading van de INA226-shunt** (het belangrijkste):

De INA226-module moet **in serie op de pluspool van de batterij** staan, tussen de batterij en alle verbruikers. Alleen zo kan ze de nettostroom meten die in en uit gaat.

```
Battery (+) ──► [IN+ shunt INA226 IN−] ──► Bus + 24V ─┬─► Charger (output)
                                                        ├─► DC-DC to Pi
                                                        ├─► ReefRun
                                                        ├─► ReefWave
                                                        └─► DC Skimmer

Battery (−) ──────────────────────────► Bus − (common)
```

De shunt ziet:
- **positieve stroom** = de batterij ontlaadt (voedt de verbruikers)
- **negatieve stroom** = de batterij laadt (vanuit de lader)

**Bedrading van het relais voor uitvaldetectie**:

De Finder 40.61.8.230 is een **detector van afwezige netspanning**: de spoel wordt gevoed met 230V en de NO/NC-contacten schakelen om wanneer het net wegvalt.

| Klem van de voet 95.95.3 | Aansluiting |
|---|---|
| A1 | Fase 230V |
| A2 | Nul 230V |
| 11 (gemeenschappelijk) | GND van de Pi (Pin 39) |
| 12 (NC) | Pin 37 van de Pi (GPIO 26, met interne pull-up) |

Net in orde → spoel bekrachtigd → NC-contact open → de GPIO leest 1 (omhooggetrokken naar 3,3V).
Uitval → de spoel valt af → het NC-contact sluit → GPIO naar GND getrokken, leest 0.

**Verbindingen Pi → INA226** (4 draden):

| GPIO van de Pi | INA226 |
|---|---|
| Pin 1 (3.3V) | VCC |
| Pin 6 (GND) | GND |
| Pin 3 (GPIO 2 SDA) | SDA |
| Pin 5 (GPIO 3 SCL) | SCL |

#### ✅ Wat u krijgt

- **Realtimebewaking**: spanning, stroom en vermogen van de batterij, SoC via coulombtelling
- **Detectie van stroomuitval in < 1 seconde** dankzij het relais
- **Automatische terugregeling**: de ReefWaves zakken naar 70 %, dan 50 %, dan 10 % naarmate de SoC daalt; de afschuimer schakelt uit in overlevingsmodus; enz.
- **Momentopnamen van de configuratie**: bij de uitval wordt de oorspronkelijke pompconfiguratie op schijf bewaard; wanneer de stroom terugkomt, wordt ze identiek hersteld
- **MQTT-buffer**: terwijl HA onbereikbaar is (bij een echte uitval bijna altijd), worden de metingen lokaal bewaard en nagezonden zodra de broker terug is → u krijgt de **volledige ontlaadcurve** in HA
- **Netwerkfailover**: valt ook de wifi-router uit, dan schakelt de Pi over op hotspotmodus om bereikbaar te blijven

---

### Niveau 3 — Geavanceerde opstelling

<p align="center">
  <img src="docs/images/level3.png" alt="level3">
</p>

> **Doel**: bewaking op afstand van de lader, een verbonden installatieautomaat voor **geplande ontlaadtests** en 4G LTE als uitwijk voor meldingen wanneer alle netwerken uitgevallen zijn.
>
> De drie uitbreidingen van dit niveau zijn **onafhankelijk** — u kunt elke combinatie installeren:

| Uitbreiding | Doel | Apart te installeren? |
|---|---|---|
| 🔌 **Victron BLE-lader** | Stille lader + laderstatus in HA | ✅ Ja |
| ⚡ **Verbonden installatieautomaat** | Geautomatiseerde ontlaadtests vanuit HA | ✅ Ja |
| 📶 **4G LTE-module** | Meldingen + toegang tot de ReefBeat-cloud wanneer de wifi uitvalt | ✅ Ja |

#### 📦 Extra hardware (boven op niveau 2)

| Onderdeel | Voorgesteld model | Richtprijs |
|---|---|---|
| ![Charger BLE](docs/images/chargeur.png) **Victron Blue Smart IP22 24/12** *(vervangt de Kepworth-lader — stil + BLE)* | [Victron Blue Smart IP22 24/12](https://www.amazon.fr/dp/B08P4Z8NL6) | ~155 € |
| ![Circuit breaker](docs/images/disjoncteur.png) **Verbonden wifi-installatieautomaat 16A met meter** | [Tongou TO-Q-SY1-JWT](https://www.amazon.fr/dp/B08ND2RGX8) | ~30 € |
| ![SIM7600G-H](docs/images/sim7600g-h.png) **4G-HAT SIM7600G-H** *(aanbevolen — op de Pi geïntegreerd, RNDIS)* | [Kubii SIM7600G-H HAT](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) | ~75 € |
| ![DC-DC 5V](docs/images/dcdc-5v.png) **DC-DC-module 24V→5V 5A** *(vereist met de SIM7600-HAT — de USB-poort van de batterij alleen kan niet beide voeden)* | [DC-DC Buck 9-36V to 5.2V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) | ~2.50 € |

*Of, als alternatief voor de SIM7600:*

| Onderdeel | Voorgesteld model | Richtprijs |
|---|---|---|
| ![Huawei E3372h](docs/images/huawei-e3372h-320.png) **4G-USB-stick Huawei E3372h-320** *(plug-and-play, geen extra voeding nodig)* | [Huawei E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) | ~40 € |
| **USB-tethering vanaf een smartphone** *(geen extra hardware, telefoon gevoed via de USB van de RPi)* | — | 0 € |

**Maximaal extra budget: ~262 €** (alle drie met SIM7600) — **Totaalbudget niveau 3: ~664 €**

#### 🔌 Bedradingsschema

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

**Installatieautomaat Tongou TO-Q-SY1-JWT**:

Een modulaire automaat voor DIN-rail, bestuurd via wifi (Tuya-protocol, in HA te integreren via [Local Tuya](https://github.com/rospogrigio/localtuya) of de officiële Tuya Cloud-integratie). Hij levert ook realtimemetingen van kWh / V / A — handig om te controleren dat de lader overschakelt op batterij wanneer u een uitval simuleert.

**Bedrading**: de automaat wordt **vlak vóór** de Victron-lader en het Finder-relais geplaatst. Schakelt u hem vanuit HA uit, dan is dat precies zoals een echte stroomuitval:

- De lader levert geen stroom meer
- Het Finder-relais ziet dat de spanning weg is → het contact schakelt om
- De Pi ziet de uitval via de GPIO en start meteen de terugregeling

**Lader Victron Blue Smart IP22 24/12 (met BLE)**:

Vervangt de Kepworth-lader die bij de batterij wordt geleverd. Naast Bluetooth Low Energy **is hij duidelijk stiller**: passieve koeling bij lage laadstroom, de ventilator slaat alleen aan bij volle laadstroom boven 8A. Ideaal als het systeem in een leefruimte staat.

Publiceert in HA:
- Toestand van de lader (`storage` / `bulk` / `absorption` / `float`)
- Uitgangsspanning en -stroom in realtime
- Foutcodes (oververhitting, batterijspanning buiten bereik…)

Configuratie: haal de **versleutelingssleutel** op in de VictronConnect-app (Settings → Product Info → Instant Readout → „Show”) en voer hem in de configuratiewizard in.

**4G-HAT SIM7600G-H** *(aanbevolen)*:

<p align="center">
  <img src="docs/images/sim7600g-h.png" alt="SIM7600G-H 4G HAT" width="300">
</p>

De [SIM7600G-H-HAT](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) (~75€) wordt via USB op de Raspberry Pi aangesloten. LTE Cat4 150 Mbps, wereldwijde banden, met GNSS-plaatsbepaling.

De wizard configureert hem automatisch in **RNDIS-modus** — de module verschijnt als een USB-netwerkinterface (`usb0`) met DHCP. Na de eerste configuratie zijn er geen PPP, QMI of AT-commando's meer nodig voor de data.

**Eerste configuratie** (afgehandeld door de wizard):
1. De APN instellen: `AT+CGDCONT=1,"IP","your_apn"`
2. Overschakelen naar RNDIS: `AT+CUSBPIDSWITCH=9011,1,1`
3. De module herstart → `usb0` verschijnt met een IP via DHCP

Na de eerste configuratie start de module bij elke opstart van de RPi automatisch in RNDIS-modus — volledig zelfstandig.

> ⚡ **Opmerking over de voeding**: de ingebouwde USB-poort van de batterij kan de Pi alleen voeden (~2,1A), maar **niet de Pi en de SIM7600-HAT tegelijk**. Voed de RPi bij gebruik van de SIM7600 via USB met een [DC-DC-buckmodule 24V→5V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) (~2.50€) die op de +24V-bus van de batterij is aangesloten.

**Test:** `python3 test_sim7600.py` voert een volledige diagnose uit (serieel, simkaart, signaal, netwerk, connectiviteit).

**LTE-bewaking**: om de 10 minuten (instelbaar) bevraagt het systeem de modem via AT-commando's en publiceert het in HA: signaalsterkte (dBm), signaalkwaliteit, operator, netwerktype (4G/3G/2G), simstatus, modemmodel, firmware, IMEI, IP en connectiviteitsstatus.

##### Alternatief Huawei E3372h-320

<p align="center">
  <img src="docs/images/huawei-e3372h-320.png" alt="Huawei E3372h-320" width="300">
</p>

De [E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) (~40€) is een eenvoudigere plug-and-playoplossing. Steek hem gewoon met een actieve simkaart in de USB-poort van de Pi — hij maakt een virtuele Ethernet-interface (`eth1`) aan, zonder configuratie. HiLink-webinterface op `http://192.168.8.1`.

> 🔑 **Pincode van de simkaart**: tijdens de configuratie detecteert de wizard of de simkaart een pincode vraagt, voert die in en stelt voor om ze **blijvend uit te schakelen**. Sterk aanbevolen — anders kan de modem na een stroomcyclus niet opnieuw verbinden.

##### Alternatief USB-tethering

Wilt u geen modem kopen, dan kunt u een **via USB aangesloten smartphone** als 4G/5G-modem gebruiken. Schakel USB-tethering in op de telefoon (Instellingen → Netwerk → Hotspot → USB-tethering), sluit hem aan op de RPi en de wizard herkent hem. De telefoon wordt via USB gevoed door de RPi (die op batterij werkt) en blijft dus geladen tijdens de uitval.

**4G-internetgateway voor de ReefBeat-apparaten** *(alle drie de LTE-opties)*: wanneer de hotspot van de RPi actief is, werkt de RPi als NAT-router — hij stuurt het internetverkeer van de ReefBeat-apparaten (verbonden met de hotspot) door via 4G. De **mobiele Red Sea-app blijft werken** tijdens een stroomuitval.

#### ✅ Wat u krijgt

- **Bediening op afstand van de netvoeding** van de batterij, vanuit HA
- **Geplande ontlaadtests**: zie het [gedeelte over de blueprint](#-blueprint-voor-de-automatische-batterijtest)
- **Volledig zicht op de lader** (modus, stroom, fouten)
- **Meting van het totale verbruik** in kWh via de Tongou-automaat
- **Meldingen, zelfs wanneer alles uitgevallen is**, dankzij 4G LTE
- **De mobiele Red Sea-app blijft werken** bij uitval (4G-gateway)
- **LTE-telemetrie in HA** — signaal, operator, netwerktype, simstatus, IMEI

---

### De autonomie vergroten

<p align="center">
  <img src="docs/images/level3_upgraded.png" alt="level3_upgraded">
</p>

> **Doel**: de batterijcapaciteit verdubbelen (of meer) voor langere uitval.

De eenvoudigste en veiligste methode is een of meer **identieke batterijen parallel** toe te voegen. LiFePO₄-batterijen met intern BMS (zoals de Kepworth 24V 60Ah) ondersteunen parallelwerking van huis uit.

#### 📦 Hardware per extra batterij

| Onderdeel | Richtprijs |
|---|---|
| 1× identieke LiFePO₄-batterij 24V 60Ah | ~260 € |
| 2× verbindingskabels 2,5 mm² (50 cm rood + 50 cm zwart, gekrompen) | ~10 € |
| 1× **zekering van 15A** in de lijn (één per extra batterij) | ~3 € |

**Budget per +60 Ah: ~273 €**

#### 🔌 Bedradingsschema voor parallelschakeling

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

#### 📝 Belangrijke regels

1. **Alleen identieke batterijen**: zelfde merk, zelfde model, bij voorkeur even oud. Batterijen met een verschillende capaciteit of leeftijd mengen overbelast de zwakste → versnelde veroudering.
2. **Balanceren vooraf**: laad elke batterij afzonderlijk tot 100 % voordat u ze parallel schakelt en controleer dat ze dezelfde spanning hebben (±0,1V). Anders verloopt de vereffening met een hoge stroom tussen de batterijen → risico op smeltende kabelschoenen.
3. **Kabels met dezelfde doorsnede**: heeft één batterij een langere of dunnere kabel, dan ontlaadt ze minder → blijvende onbalans.
4. **Eén zekering per batterij**, niet één gemeenschappelijke: valt een batterij uit, dan wordt alleen die afgekoppeld.
5. **Geen wijziging aan de INA226-shunt**: hij blijft op de gemeenschappelijke bus en ziet de **totale** stroom van beide batterijen — precies wat nodig is voor de SoC.

#### 📊 Opgetelde capaciteiten en geschatte autonomie

Voor een typische opstelling (2× ReefWave 45 + 1× ReefRun 12000 + DC Skimmer + Pi):

| Configuratie | Bruikbare capaciteit | Gewenste autonomie 24 u |
|---|---|---|
| 1× 60 Ah | 1228 Wh | haalbaar (geschat 32 u) |
| 2× 60 Ah | 2457 Wh | ruim (geschat meer dan 60 u) |
| 3× 60 Ah | 3686 Wh | luxe (meer dan 90 u) |

> ⚠️ Voer de wizard `configure.py` opnieuw uit na het toevoegen van een batterij om de totale capaciteit in `config.json` bij te werken. De scenarioberekening houdt er dan automatisch rekening mee.

---

## ⚙️ Configuratie

De wizard `configure.py` is interactief en tweetalig (FR/EN volgens de systeemtaal). Hij leidt u door verschillende stappen:

1. **Netwerk** — bevestiging van de wifi-SSID (gelezen uit NetworkManager)
2. **Detectie van de ReefBeat-apparaten** — automatische scan van het subnet, selectie van de apparaten die u wilt beveiligen
3. **Detectie van stroomuitval** — GPIO van het relais (aanbevolen) of stroombewaking
4. **Batterij** — capaciteit van het pack (Ah)
5. **Bewaking** — INA226 (verplicht, automatisch herkend op de I2C) + Victron BLE (optioneel)
6. **Back-upmodus** — keuze uit:
   - **Auto** (aanbevolen): u stelt een gewenste autonomie in, de wizard herkent de Pi, vraagt naar de bijkomende verbruikers en berekent de optimale SoC-niveaus en intensiteiten
   - **Eenvoudig**: één back-upsnelheid voor alles
7. **MQTT** — verbindingsinstellingen voor Home Assistant
8. **Pushmeldingen** — ntfy.sh-topic + 4G LTE als uitwijk (E3372h of tethering) + NAT-gateway
   Daarna de optionele **bewaking van de Poseidon-modus**
9. **Geplande herstart** — automatische herstart van de RPi via cron (overgeslagen bij werking op batterij)
10. **Pollinterval**

Het resultaat wordt opgeslagen in `config.json` en kan zo nodig met de hand worden aangepast.

---

## 🏠 Home Assistant

### Automatisch gepubliceerde sensoren

Alle sensoren verschijnen automatisch in HA zodra de MQTT-discoveryconfiguraties gepubliceerd zijn.

| Sensor | Beschrijving |
|---|---|
| `sensor.reef_battery_voltage` | Batterijspanning (V) |
| `sensor.reef_battery_current` | Stroom (A, + = ontlading) |
| `sensor.reef_battery_power` | Vermogen (W) |
| `sensor.reef_battery_soc` | Laadtoestand (%) |
| `sensor.reef_battery_power_state` | mains / battery |
| `sensor.reef_battery_pump_intensity` | Gemiddelde pompintensiteit (%) |
| `sensor.reef_battery_runtime` | Geschatte autonomie (u) — toont altijd „als de stroom nu uitviel” |
| `sensor.reef_battery_outage_duration` | Duur van de lopende uitval (min) |
| `sensor.reef_battery_network_mode` | client / rejoin / hotspot |
| `sensor.reef_battery_monitor_source` | ina226 |

**Als Victron BLE geconfigureerd is** (niveau 3):

| Sensor | Beschrijving |
|---|---|
| `sensor.reef_battery_charger_voltage` | Uitgangsspanning van de lader (V) |
| `sensor.reef_battery_charger_current` | Uitgangsstroom van de lader (A) |
| `sensor.reef_battery_charger_state` | bulk / absorption / float / storage |
| `sensor.reef_battery_charger_error` | no_error / … |
| `sensor.reef_battery_charger_power` | Uitgangsvermogen van de lader (W) |

**Stabiele markeringen.** Elke meetsensor hierboven draagt een attribuut `reef_role` (`battery_power`, `battery_soc`, `power_state`, `runtime`, `charger_power`…): [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) en de blueprint voor de batterijtest vinden de entiteiten daarmee, zodat het hernoemen van een entiteit in Home Assistant niets stukmaakt. De sensor voor de pompintensiteit draagt ook een attribuut `controllers` met de pompen die deze service aanstuurt (apparaatnaam, hardware-id en kanaal van een ReefRun-pomp): de kaart toont die pompen in haar energiestroomweergave en volgt de lijst nadat `configure.py` opnieuw is uitgevoerd en de service is herstart.

**Als 4G LTE geconfigureerd is** (niveau 3):

| Sensor | Beschrijving |
|---|---|
| `sensor.reef_battery_lte_signal` | Signaalsterkte (dBm) |
| `sensor.reef_battery_lte_signal_quality` | Signaalkwaliteit (RSSI-schaal 0-31) |
| `sensor.reef_battery_lte_operator` | Naam van de operator (bv. Orange F) |
| `sensor.reef_battery_lte_network_type` | Netwerktype (LTE/HSPA+/EDGE/GSM) |
| `sensor.reef_battery_lte_sim_status` | Simstatus (ready/pin_required/absent) |
| `sensor.reef_battery_lte_connected` | Internet bereikbaar via 4G (ON/OFF) |
| `sensor.reef_battery_lte_ip` | IP-adres van de LTE-interface |
| `sensor.reef_battery_lte_model` | Modemmodel |
| `sensor.reef_battery_lte_manufacturer` | Fabrikant van de modem |
| `sensor.reef_battery_lte_firmware` | Firmwareversie van de modem |
| `sensor.reef_battery_lte_imei` | IMEI van de modem |

De LTE-sensoren worden om de 10 minuten bijgewerkt (instelbaar via `lte_monitor.check_interval_min` in `config.json`).

### MQTT-buffer

Tijdens een uitval zijn HA en de MQTT-broker bijna altijd onbereikbaar (ze hangen aan dezelfde netvoeding). De service schrijft alle metingen naar `/var/lib/reefbeat-energy-backup/mqtt/messages.jsonl` en zendt ze automatisch na wanneer de broker terug is → u krijgt de volledige curve achteraf, zonder gaten.

Optionele configuratie in `config.json`:

```json
"mqtt": {
  "buffer_dir": "/var/lib/reefbeat-energy-backup/mqtt",
  "buffer_retention_days": 7
}
```

---

## 🔀 Netwerkfailover — volledig verloop

Wanneer een stroomuitval wordt gedetecteerd en de thuisrouter uitvalt, verloopt het als volgt:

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

## 📱 Pushmeldingen (ntfy.sh)

Ontvang meldingen rechtstreeks op uw telefoon, zonder Home Assistant, via de gratis dienst [ntfy.sh](https://ntfy.sh).

**Instellen:**
1. Installeer de ntfy-app ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [iOS](https://apps.apple.com/app/ntfy/id1625396347))
2. Abonneer u op uw topic (ingesteld tijdens de wizard)
3. Dat is alles — de meldingen worden automatisch verstuurd bij een stroomuitval

**Gemelde gebeurtenissen** (alleen tijdens een uitval):
- ⚡ Stroomuitval gedetecteerd (met SoC en geschatte autonomie)
- ✅ Stroom hersteld (met de duur van de uitval)
- 🟡🟠🔴 Wijzigingen van pompniveau (eco → overleven → kritiek)
- 🚨 Batterij kritiek laag (herhaalde meldingen om de 60 s)
- 📡 Status van de netwerkfailover

**Prioriteiten:** uitval = `high` (geluid), kritiek = `urgent` (aanhoudend alarm), info = `default` (stil)

**Test vanaf de opdrachtregel:**

```bash
python3 test_notif.py                     # Simple test
python3 test_notif.py --type outage       # Simulate power outage
python3 test_notif.py --type critical     # Simulate critical battery (alarm)
python3 test_notif.py --type restored     # Simulate power restored
python3 test_notif.py --lte              # Force send via 4G modem
python3 test_notif.py --message "Hello"   # Custom message
```

---

## 🔱 Bewaking van de Poseidon-modus

De [Poseidon-modus](https://github.com/Elwinmage/ha-reefbeat-component/blob/main/doc/en/poseidon.md#poseidon-mode) richt uw ReefBeat-apparaten op een MQTT-relay binnen Home Assistant. Valt dat relay uit, dan verliezen de apparaten de Red Sea-cloud. Deze service houdt het relay van buitenaf in het oog en zet de apparaten terug op de Red Sea-broker.

| Situatie | Wat er gebeurt |
|---|---|
| Het relay antwoordt en minstens één apparaat wisselt gegevens uit met Red Sea | Niets: houdt de lijst van de apparaten en hun sleutels actueel |
| Niets in Poseidon-modus | Niets |
| Geen antwoord, of helemaal geen verkeer | Stuurt een melding en controleert opnieuw na `retry_delay_min` |
| Nog steeds in fout, Red Sea-broker bereikbaar | **Alle** apparaten terug in de normale modus, daarna een melding die ze opsomt |
| Nog steeds in fout, Red Sea-broker onbereikbaar | Niets, de apparaten blijven ongemoeid: het internet ligt plat |
| De hotspot gaat zo meteen starten | Eerst alle apparaten terug in de normale modus, zonder enige controle: op de hotspot kunnen ze het relay niet bereiken. De controles pauzeren tot de hotspot stopt |

Een apparaat in onderhoud schakelt de andere nooit om: het volstaat dat één apparaat praat. In het slechtste geval zijn de apparaten ongeveer 20 minuten na een storing terug, wat ruimte laat voor een herstart van Home Assistant. De bewaking schakelt nooit over naar de Poseidon-modus: dat doet u zelf opnieuw vanuit Home Assistant, zodra het hersteld is.

### Instellen

`python3 configure.py` vraagt ernaar, of bewerk `config.json`:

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

`port` en `key` komen uit *Poseidon > Configureren > Poseidon-instellingen* in Home Assistant. Test ze met:

```bash
python3 poseidon_watchdog.py --config config.json status
```

Herstart daarna de service. De cache bevat de sleutels van uw apparaten en wordt dus alleen voor de eigenaar leesbaar weggeschreven. `config.json` bevat de sleutel van de bewaking: houd het bestand privé.

> [!NOTE]
> Een installatie die vanaf een eerdere versie is bijgewerkt, heeft het pakket `cryptography` nodig: `pip3 install --break-system-packages cryptography`. Zonder dat pakket blijft de bewaking uit, en het logboek zegt het.

> [!NOTE]
> Alleen de apparaten van de back-up kunnen zich bij de hotspot aansluiten (MAC-whitelist). Een apparaat in Poseidon-modus dat onbereikbaar is voordat die start, en dat niet in uw back-uplijst staat, blijft op het relay tot het thuisnetwerk terug is; de melding noemt het bij naam.

Om het relay te bewaken zonder de hardware voor de energieback-up, voert u de module op zichzelf uit op om het even welke machine met Python en `cryptography`: `python3 poseidon_watchdog.py --config config.json run`.

---

## 🤖 Blueprint voor de automatische batterijtest

> **Alleen beschikbaar met niveau 3** (vereist de Tongou-automaat).

Deze Home Assistant-blueprint start geregeld een **echte ontlaadtest**: hij schakelt de netautomaat 40 minuten uit, volgt de ontlaadcurve en vergelijkt die met de voorspelling die het scenario heeft berekend.

### Hoe het werkt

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

### Installatie van de blueprint

1. Ga in Home Assistant naar **Instellingen → Automatiseringen en scènes → Blueprints**
2. Klik op **Blueprint importeren** (rechtsonder)
3. Plak deze URL:
   ```
   https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/refs/heads/main/blueprints/reef_battery_test.yaml
   ```
4. Klik op **Voorbeeld** en daarna op **Blueprint importeren**
5. Ga naar **Automatiseringen → Automatisering toevoegen → Aanmaken vanuit blueprint**
6. Kies **reefbeat⚡Backup — Battery Test**
7. Vul in: planning, persoon, meldingsdienst, schakelaar van de automaat, sensoren voor SoC/spanning/vermogen, batterijcapaciteit, testduur, tolerantie, noodspanningsdrempel

### Belangrijke voorzorgen

⚠️ **Start nooit een test wanneer er niemand thuis is**: is de batterij in slechte staat of het scenario verkeerd afgesteld, dan kan de test na de 40 minuten tot een volledige stilstand van de pompen leiden. Iemand moet met de hand kunnen ingrijpen.

⚠️ **Eerste gebruik**: doe eerst een **handmatige** test (de automaat 5-10 min met de hand uitschakelen) om te controleren dat het hele systeem correct reageert, voordat u automatische tests van 40 min plant.

⚠️ **Tijdstip**: vermijd de voedertijden van vissen en koralen. Kies een rustig moment.

---

## 📁 Projectstructuur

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

## 🔧 Opdrachtregelhulpmiddelen

| Opdracht | Beschrijving |
|----------|--------------|
| `python3 configure.py` | Opnieuw configureren (de wizard opnieuw uitvoeren) |
| `python3 test_reefbeat.py` | De communicatie met de ReefBeat-apparaten testen |
| `python3 test_reefbeat.py --read` | De huidige toestand van alle apparaten lezen |
| `python3 test_reefbeat.py --test-all` | Volledige testcyclus (lezen → wijzigen → controleren → herstellen) |
| `python3 test_sim7600.py` | De 4G-module SIM7600G-H testen (serieel, simkaart, signaal, connectiviteit) |
| `python3 test_notif.py` | De pushmeldingen testen |
| `python3 update.py` | Op updates controleren |
| `python3 update.py --install` | De beschikbare update installeren |
| `python3 ble_scan.py` | Naar Victron BLE-apparaten zoeken |
| `python3 setup.py --check` | De afhankelijkheden en de hardware controleren |

---

## ⏰ Geplande herstart

De wizard kan een automatische herstart van de RPi via cron instellen om stabiliteitsproblemen op lange termijn te voorkomen (geheugenlekken, zombieprocessen). De herstart wordt **automatisch overgeslagen als het systeem op batterij werkt** — vóór het herstarten wordt de GPIO van het relais gecontroleerd.

Configuratievoorbeeld (via de wizard):
- Interval: elke dag (instelbaar van 1 tot 30 dagen)
- Tijdstip: 01:00 (om het even welk HH:MM)
- Cron-taak: `/etc/cron.d/reefbeat-reboot`
- Controlescript: `/usr/local/bin/reefbeat-reboot-check.sh`

Om hem handmatig uit te schakelen:

```bash
sudo rm /etc/cron.d/reefbeat-reboot
```

---

## 🔄 Updates

### Vanuit Home Assistant

Een `update`-entiteit verschijnt automatisch in HA (`update.reef_battery_update`). Ze toont de huidige en de nieuwste versie, met een knop **Installeren** wanneer er een update beschikbaar is — net als bij elke HA-add-on.

De service controleert GitHub om de 6 uur (instelbaar). Na een klik op „Installeren” wordt de update gedownload, wordt van config.json een back-up gemaakt en herstart de service automatisch.

### Vanaf de opdrachtregel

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

## 🔌 Power Flow Card Plus (optioneel dashboard)

> [!TIP]
> [ha-reef-card](https://github.com/Elwinmage/ha-reef-card/blob/main/doc/nl/energybackup.nl.md#noodstroomvoorziening) tekent deze weergave vanzelf: geen YAML, geen templatesensor. De handmatige configuratie hieronder is alleen nuttig voor een eigen dashboard.

<p align="center">
  <img src="docs/images/power-flow-card.png" alt="Powerflow Card center">
</p>

U kunt de energiestromen van het batterijsysteem in een Home Assistant-dashboard weergeven met [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) (*Instellingen > Marketplace*).

De kaart toont in realtime de energiestromen tussen het net (mains), de batterij en elke pomp (ReefWave-stromingspompen, ReefRun-opvoerpomp, DC Skimmer), met dynamische pictogrammen die veranderen naargelang de toestand van de pomp.

> 💡 **Met [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) hoeft u niets van wat volgt met de hand te schrijven.** Kies het apparaat `Reef Battery Backup` in de kaart: ze vindt de sensoren van de service en uw pompen en configureert Power Flow Card Plus zelf (Power Flow Card Plus moet wel geïnstalleerd zijn; de kaart verwijst u ernaar wanneer ze ontbreekt). De handmatige configuratie hieronder is voor een dashboard zonder ha-reef-card.

#### Templatesensoren voor de pompknooppunten

Voeg deze templatesensoren toe aan uw `configuration.yaml` om de pompsnelheden voor de Power Flow Card samen te voegen. Pas de entiteits-id's aan uw apparaten aan:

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

#### Dynamische pictogrammen via `config-template-card`

`power-flow-card-plus` ondersteunt slechts één statisch pictogram per `individual`-knooppunt ([discussie nr. 355](https://github.com/flixlix/power-flow-card-plus/discussions/355)). Om de pictogrammen te laten wisselen naargelang de pomptoestand (`redsea:gyre-off/min/med/max`, `redsea:pump-on/off`, `redsea:skimmer-on/off`), omhult u de kaart met [`config-template-card`](https://github.com/iantrich/config-template-card) (*Instellingen > Marketplace*): de omhulling evalueert de `${...}`-variabelen opnieuw telkens wanneer een vermelde entiteit van toestand verandert en geeft de uiteindelijke configuratie door aan de binnenste kaart.

Volledig werkend voorbeeld (pas de entiteits-id's aan uw apparaten aan):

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

Opmerkingen bij de waarden:

- **Batterij**: `sensor.reef_battery_backup_puissance` is positief terwijl de batterij ontlaadt, en dat is wat Power Flow Card Plus van één enkele batterij-entiteit verwacht. Stel `invert_state: true` **niet** in: laden en ontladen zouden worden omgewisseld en het aquariumknooppunt zou tijdens een uitval op 0 W blijven staan.
- **Net**: de entiteit `grid` moet een vermogen in W zijn. `sensor.reef_battery_backup_puissance_chargeur` bestaat alleen met een Victron-lader (niveau 3); laat zonder die lader het blok `grid` weg. De lader voedt zowel de batterij als de pompen, dus de kaart toont `ladervermogen − batterijlading` op het aquariumknooppunt.
- **Topologie** (Power Flow Card Plus 0.5.0 en later): `topology: battery_hub` komt overeen met de bedrading van deze back-up, waarbij de batterij op de bus tussen de lader en de pompen zit (een gelijkstroom-UPS: elke verbruiker loopt via de batterij). De kaart tekent dan net → batterij → aquarium, en nooit een draad net → aquarium die de batterij omzeilt. Oudere versies negeren de optie en tekenen de `standard`-indeling. Gebruik `isolated_battery` niet: die verwijdert de draad net ↔ batterij, en dat is net de draad die de lader gebruikt.
- **Aquarium**: de waarde van het knooppunt `home` wordt door de kaart berekend. De `entity` ervan (de teller van de verbruikte energie) is alleen wat een klik op het knooppunt opent.
- **ReefRun-pompen**: de `number`-entiteiten van de snelheid worden rechtstreeks gebruikt; daarvoor is geen templatesensor nodig.

> 💡 De pictogrammen `redsea:gyre-*`, `redsea:pump-*` en `redsea:skimmer-*` komen uit het aangepaste pictogrammenpakket van [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component).

---

## ⚠️ Belangrijk: ReefWave en cloudsynchronisatie

> **ReefWave-apparaten zijn „cloudslaven”** — het zijn de enige ReefBeat-apparaten die door de Red Sea-cloud worden aangestuurd en niet lokaal.

Wanneer reefbeat⚡Backup tijdens een uitval het golfprogramma van een ReefWave wijzigt (intensiteit verlagen, overschakelen op een gelijkmatige stroming), gebruikt het de **lokale HTTP-API**, die perfect werkt — het apparaat verandert onmiddellijk van gedrag.

**De Red Sea-cloud en de mobiele app weten echter niets van die wijziging**. De cloud denkt nog steeds dat de ReefWave haar oorspronkelijke schema draait. Dat betekent:

**Tijdens een uitval:**
- ✅ De ReefWave draait fysiek op de verlaagde intensiteit (de lokale API werkt)
- ✅ Home Assistant ziet de juiste toestand (leest rechtstreeks van het apparaat)
- ⚠️ De mobiele ReefBeat-app toont het oude schema (leest uit de cloud)

**Wanneer de stroom terugkomt:**
- ✅ reefbeat⚡Backup herstelt het oorspronkelijke golfprogramma uit zijn momentopname
- ✅ Het apparaat, Home Assistant en de mobiele app lopen weer gelijk
- ✅ Geen handmatige tussenkomst nodig

**In de praktijk** is dat geen probleem: tijdens een uitval beheert u geen golfprogramma's in de app. Wat telt, is dat de pompen fysiek op de juiste intensiteit draaien en dat alles correct wordt hersteld wanneer de stroom terugkomt.

> 💡 Deze beperking geldt alleen voor de ReefWave. De ReefRun (opvoerpompen, afschuimers) worden lokaal aangestuurd en blijven altijd gelijklopen met de app.

---

## 🐛 Problemen oplossen

Veelvoorkomende problemen:

- `Failed to add edge detection` → installeer `python3-rpi-lgpio`
- De INA226 leest `0.000A` → controleer dat de shunt in serie is bedraad
- Victron `'Scanner' has no attribute 'scan'` → incompatibele versie van `victron-ble`
- Sensoren van de MQTT-discovery ontbreken → controleer de inloggegevens en `base_topic`
- `runtime_h` toont `-1.0` → werk bij naar de nieuwste versie (opgelost)

---

## 📜 Licentie

MIT
