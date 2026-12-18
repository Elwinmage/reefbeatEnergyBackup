# reefbeat⚡Backup

> Parte dell'[**ecosistema di progetti ReefTech**](https://elwinmage.github.io/reeftank/it.html)
>
> <a href="https://elwinmage.github.io/elwintech/it/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> ReefTech è il polo acquario di [**ElwinTech**](https://elwinmage.github.io/elwintech/it/) — tutta la casa in Home Assistant, con la sua vista 3D animata.
<p align="center">
  <img src="icon.png"  width="50%"/>
</p>

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

# Supported Languages: [<img src="https://flagicons.lipis.dev/flags/4x3/gb.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.md) [<img src="https://flagicons.lipis.dev/flags/4x3/fr.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.fr.md) [<img src="https://flagicons.lipis.dev/flags/4x3/de.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.de.md) [<img src="https://flagicons.lipis.dev/flags/4x3/es.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.es.md) [<img src="https://flagicons.lipis.dev/flags/4x3/it.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.it.md) [<img src="https://flagicons.lipis.dev/flags/4x3/nl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.nl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pt.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pt.md)

---
Sistema autonomo di monitoraggio e gestione di una batteria di backup per acquari marini Red Sea (ReefWave, ReefRun, DC Skimmer, DC Pump).

<!-- ecosystem:start -->

## Progetti correlati

I progetti ReefTech si incastrano tra loro: le integrazioni portano la tua attrezzatura in Home Assistant, la scheda la mostra e la pilota, e il backup la mantiene in funzione durante un blackout. Ognuno funziona anche da solo.

<p align="center"><a href="https://elwinmage.github.io/reeftank/"><img src="https://raw.githubusercontent.com/Elwinmage/reeftank/main/assets/flower/ecosystem-flower.png" width="480" alt="ReefTech project ecosystem" /></a></p>

<table>
  <tr>
    <th width="100px"></th>
    <th>Progetto</th>
    <th>Ruolo</th>
    <th>Funziona con</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/main/icon.png" width="64" alt="ha-reefbeat-component" /></td>
    <td>🐠<br /><a href="https://github.com/Elwinmage/ha-reefbeat-component"><b>ha-reefbeat-component</b></a></td>
    <td>Dispositivi Red Sea ReefBeat, pilotati in locale senza cloud: ReefATO+, ReefControl, ReefControl-Power, ReefDose, ReefLed, ReefMat, ReefRun e ReefWave.<br />blueprint di allerta per modalità anomale, calibrazioni e batteria scarica. <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/refs/heads/main/blueprints/automation/redsea_alerts.en.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled." /></a></td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-aquamedic-component/main/icon.png" width="64" alt="ha-aquamedic-component" /></td>
    <td>🌊<br /><a href="https://github.com/Elwinmage/ha-aquamedic-component"><b>ha-aquamedic-component</b></a></td>
    <td>Pompe Aqua Medic tramite l'API cloud Gizwits: pompe di movimento EcoDrift e SmartDrift, pompe DC Runner di risalita e dello schiumatoio, pompe dosometriche Reefdoser EVO 1, EVO 3 ed EVO 5.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-vson-component/main/icon.png" width="64" alt="ha-vson-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-vson-component"><b>ha-vson-component</b></a></td>
    <td>Alimentatori automatici VSON tramite l'API cloud VSON: l'alimentatore WP8621 (alimenta, batteria, avviso cibo scarso) e rilevamento generico di qualsiasi altro dispositivo VSON. Il WP8621 può anche funzionare totalmente in locale con ESPHome.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-maintenance-component/main/icon.png" width="64" alt="ha-reef-maintenance-component" /></td>
    <td>🐙<br /><a href="https://github.com/Elwinmage/ha-reef-maintenance-component"><b>ha-reef-maintenance-component</b></a></td>
    <td>Tracciamento di pulizia e usura per l'attrezzatura che Home Assistant non può interrogare: pompe di movimento, pompe di risalita, schiumatoi, reattori, tutto ciò che curi a mano.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-card/main/icon.png" width="64" alt="ha-reef-card" /></td>
    <td>🪸<br /><a href="https://github.com/Elwinmage/ha-reef-card"><b>ha-reef-card</b></a></td>
    <td>Vista grafica interattiva di ogni dispositivo sulla tua dashboard, e unico modo per modificare le programmazioni avanzate. Legge le quattro integrazioni tramite il contratto <code>reef_role</code> comune, senza configurazione lato scheda. Disegna anche i flussi di energia di reefbeatEnergyBackup. La sua scheda acquario dà vita alla vostra vasca con ha-reeftank-component.</td>
    <td>tutte e quattro le integrazioni, e ha-reeftank-component per l'acquario</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reeftank-component/main/icon.png" width="64" alt="ha-reeftank-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-reeftank-component"><b>ha-reeftank-component</b></a></td>
    <td>Un'immagine viva della vostra vasca sulla plancia: la vostra foto, illuminata dalle vostre vere lampade, con pesci e coralli animati, e sopra i vostri dispositivi ed entità. Conserva gli acquari e la loro fauna, registra le alimentazioni.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reeftank-catalog/main/icon.png" width="64" alt="reeftank-catalog" /></td>
    <td>🐡<br /><a href="https://github.com/Elwinmage/reeftank-catalog"><b>reeftank-catalog</b></a></td>
    <td>Pesci, coralli e texture della scheda acquario, scaricati e tenuti aggiornati da ha-reeftank-component.</td>
    <td>ha-reeftank-component</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reef-colorimeter/main/icon.png" width="64" alt="reef-colorimeter" /></td>
    <td>🧪<br /><a href="https://github.com/Elwinmage/reef-colorimeter"><b>reef-colorimeter</b></a></td>
    <td>Una camera stampata in 3D e una fotocamera ESP32-S3 che leggono al posto dell'occhio i test colorimetrici dell'acqua (nitrato, nitrito, iodio…), da sole o da Home Assistant. Valori registrati in ha-reeftank-component, con la loro tendenza e la dose che una ReefDose o una Reefdoser EVO in dosaggio assistito ne ricava, applicata dopo il vostro sì.</td>
    <td>ha-reeftank-component, e ha-reefbeat-component o ha-aquamedic-component per il dosaggio assistito</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-blueprints/main/icon.png" width="64" alt="ha-reef-blueprints" /></td>
    <td>🐬<br /><a href="https://github.com/Elwinmage/ha-reef-blueprints"><b>ha-reef-blueprints</b></a></td>
    <td>Blueprint di automazione comuni a tutto l'ecosistema: manutenzioni scadute trovate tramite il contratto <code>reef_role</code>, dispositivi diventati irraggiungibili, un test periodico dei riscaldatori e una sorveglianza dei relè. Otto lingue.</td>
    <td>tutte e quattro le integrazioni</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/icon.png" width="64" alt="reefbeatEnergyBackup" /></td>
    <td>⚡<br /><b>reefbeatEnergyBackup</b><br /><i>(questo repository)</i></td>
    <td>Backup a batteria in caso di blackout. Un pacco 24V LiFePO₄ gestito da un Raspberry Pi, con degrado progressivo della velocità delle pompe in base allo stato di carica.</td>
    <td>da solo, o insieme a ha-reefbeat-component e ha-reef-card</td>
  </tr>
</table>

Sono tutti documentati insieme sulla [pagina del progetto ReefTech](https://elwinmage.github.io/reeftank/).

<!-- ecosystem:end -->

## ⚡ Funzioni

- **Monitoraggio della batteria** tramite INA226 (I2C, principale) + Victron BLE (ausiliario facoltativo per lo stato del caricabatterie)
- **Rilevamento istantaneo delle interruzioni** tramite un relè a 230 V su un GPIO
- **Riduzione progressiva delle pompe** — livelli basati sul SoC, calcolati automaticamente a partire da un'autonomia desiderata
- **Controllo per dispositivo** — ogni ReefWave / ReefRun / Skimmer ha la propria intensità per livello
- **Failover di rete su 3 livelli** — Wi-Fi normale → riconnessione → hotspot autonomo
- **Notifiche push** — tramite [ntfy.sh](https://ntfy.sh) (gratuito, senza account) + ripiego 4G LTE
- **Gateway internet 4G** — quando l'hotspot è attivo, instrada il traffico ReefBeat sul 4G così l'app mobile Red Sea continua a funzionare
- **Integrazione Home Assistant** — autodiscovery MQTT (10 sensori + caricabatterie se c'è Victron)
- **Buffer MQTT con reinvio** — i dati di un'interruzione di HA non vanno mai persi
- **Rilevamento automatico** — durante la configurazione scandisce la rete alla ricerca dei dispositivi ReefBeat
- **Sorveglianza della modalità Poseidon** — tiene d'occhio il relay MQTT di [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) e riporta i dispositivi in modalità normale quando si guasta
- **Aggiornamento automatico** — controlla su GitHub le nuove versioni, entità di aggiornamento in HA con pulsante «Installa»
- **Riavvio programmato** — riavvio automatico della RPi tramite cron, saltato se si è a batteria
- **Bilingue** — interfaccia FR/EN secondo la lingua di sistema

## 📋 Indice

- [Installazione rapida](#-installazione-rapida)
- [Livelli di montaggio dell'hardware](#-livelli-di-montaggio-dellhardware)
  - [Livello 1 — Montaggio di base](#livello-1--montaggio-di-base)
  - [Livello 2 — Montaggio normale (consigliato)](#livello-2--montaggio-normale-consigliato)
  - [Livello 3 — Montaggio avanzato](#livello-3--montaggio-avanzato)
  - [Aumentare l'autonomia](#aumentare-lautonomia)
- [Configurazione](#️-configurazione)
- [Home Assistant](#-home-assistant)
- [Blueprint di prova della batteria](#-blueprint-di-prova-automatica-della-batteria)
- [Notifiche push](#-notifiche-push-ntfysh)
- [Sorveglianza della modalità Poseidon](#-sorveglianza-della-modalità-poseidon)
- [Struttura del progetto](#-struttura-del-progetto)
- [Risoluzione dei problemi](#-risoluzione-dei-problemi)

---

## 🚀 Installazione rapida

```bash
curl -sL https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/install.sh | sudo bash
```

Il programma di installazione:

1. Scarica l'ultima versione
2. Attiva l'I2C sulla Pi se necessario (`raspi-config nonint do_i2c 0`)
3. Installa `python3-rpi-lgpio` (compatibile con Pi 5 / kernel 6.6+) e le dipendenze Python
4. Avvia la procedura guidata interattiva, che:
   - Scandisce la rete alla ricerca dei dispositivi ReefBeat
   - Recupera l'SSID del Wi-Fi e gli indirizzi MAC dei vostri dispositivi
   - Rileva automaticamente il modello della vostra Raspberry Pi
   - Calcola i livelli di SoC a partire da un'**autonomia desiderata** (12 h, 24 h…)
   - Configura la batteria, il monitoraggio INA226 + Victron facoltativo e MQTT
5. Installa e attiva il servizio systemd
6. Facoltativamente avvia subito il servizio

## 🔄 Gestione del servizio

Il programma di installazione crea un servizio systemd chiamato `reefbeat-energy-backup`:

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

Per riconfigurare in qualsiasi momento:

```bash
python3 ~/scripts/reefbeatEnergyBackup/configure.py
sudo systemctl restart reefbeat-energy-backup
```

---

## 🔧 Livelli di montaggio dell'hardware

Il sistema si costruisce in tre livelli, ognuno dei quali aggiunge funzioni. Potete partire dal livello 1 e ampliare gradualmente.

### Livello 1 — Montaggio di base

<p align="center">
  <img src="docs/images/level1.png" alt="level1">
</p>

> **Obiettivo**: alimentare le pompe a batteria durante le interruzioni di corrente, senza monitoraggio né automazione.

#### 📦 Hardware

| Componente | Modello suggerito | Prezzo indicativo |
|---|---|---|
| ![Battery](docs/images/batterie.png) **Batteria LiFePO₄ 24V 60Ah** *(caricabatterie 24V/5A incluso)* | [Kepworth 24V 60Ah](https://www.amazon.fr/dp/B0F3X3LB9K) | ~260 € |
| ![Jack connector](docs/images/jack.png) **Adattatore jack per ReefWave** | Connettore jack 5,5 × 2,1 mm con fili liberi | ~5 € |
| ![RSRun connector](docs/images/rsrun.png) **Connettore IP68 a 4 pin per ReefRun/Skimmer** | [Connettore IP68 a 4 poli](https://fr.aliexpress.com/item/1005009386771716.html) | ~5 € |
| Cablaggio (cavo rosso/nero da 2,5 mm², capicorda, guaina termorestringente, fusibile da 15A) | — | ~20 € |

**Budget del livello 1: ~290 €**

> 🔊 **Nota sul rumore**: il caricabatterie incluso con la batteria Kepworth ha una ventola di raffreddamento attiva piuttosto rumorosa. Se pensate di installarlo vicino a una zona giorno, mettetelo più lontano (lavanderia, garage) oppure passate direttamente al [livello 3](#livello-3--montaggio-avanzato) con il caricabatterie Victron Blue Smart, molto più silenzioso (raffreddamento passivo a basso carico).

#### 🔌 Schema di cablaggio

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

#### 📝 Come funziona

Il principio: **la batteria è in serie tra il caricabatterie e i carichi**. Il caricabatterie (incluso con la batteria Kepworth) la mantiene costantemente carica in modalità di mantenimento (float), e la batteria alimenta automaticamente quando manca la rete — senza commutatore né elettronica intermedia.

- **ReefWave**: usano il connettore **jack 5,5 × 2,1 mm** (positivo al centro)
- **ReefRun e DC Skimmer**: usano il **connettore stagno IP68 a 4 pin** (la pompa ha il proprio regolatore, i 24V non regolati vanno bene)
- Il caricabatterie incluso resta sempre collegato: passa automaticamente in mantenimento una volta raggiunta la carica completa

#### 🔌 Guida alla realizzazione dei cavi

##### ReefWave — jack 5,5 × 2,1 mm

<p align="center">
  <img src="docs/images/jack-polarity.png" alt="Jack polarity +24V center" width="200">
</p>

| Pin | Collegamento |
|-----|--------------|
| **Pin centrale** (interno) | **+24V** |
| **Manicotto esterno** | **GND (−)** |

Polarità standard con positivo al centro. Saldate o crimpate un filo rosso da 2,5 mm² sul pin centrale e un filo nero sul manicotto.

##### ReefRun / DC Skimmer — connettore IP68 a 4 pin

<p align="center">
  <img src="docs/images/rsrun-pinout.png" alt="IP68 4-pin connector pinout" width="300">
</p>

| Pin | Colore | Collegamento |
|-----|--------|--------------|
| **1** (rosso) | Rosso | **+24V** |
| **2** (rosso) | Rosso | **+24V** |
| **3** (bianco) | Nero | **GND (−)** |
| **4** (bianco) | Nero | **GND (−)** |

> ⚠️ **Distinzione importante:**
>
> - **DC Skimmer** (un solo motore): basta cablare i **pin 1 e 3** (+24V e GND). I pin 2 e 4 possono restare scollegati.
> - **Pompa di risalita (ReefRun)**: **dovete cablare tutti e 4 i pin** — pin 1+2 per +24V, pin 3+4 per GND. La pompa di risalita assorbe più corrente e usa entrambe le coppie di pin per ripartire il carico. Cablare solo 2 pin può surriscaldare il connettore.

> 🔴 **CRITICO — verificate con un multimetro prima di collegare alla batteria!**
>
> 1. Impostate il multimetro sulla **tensione continua**
> 2. Toccate con i puntali i pin 1 (+) e 3 (−) del cavo assemblato
> 3. Collegate per un attimo alla batteria
> 4. Verificate di leggere **da +24V a +28V** (non negativo!)
> 5. Una polarità invertita **distruggerà** all'istante il controller ReefBeat
>
> **Controllate due volte ogni cavo prima del primo utilizzo. Non c'è una seconda possibilità.**

> ⚠️ **Sicurezza**: un **fusibile da 15A** sul polo + della batteria, subito dopo la batteria, è obbligatorio. Questo valore corrisponde alla portata del cavo da 2,5 mm² (~16A max) e lascia un margine confortevole rispetto all'assorbimento di picco tipico di ~9A (2× ReefWave 45 + ReefRun 12000 + Skimmer + Pi). In caso di cortocircuito lato carichi, è ciò che salva la batteria (e la vostra casa).

> 🔧 **Problema del sensore di bicchiere pieno del DC Skimmer**: alimentato dalla batteria LiFePO₄ (26-27V invece dei 24V originali), il **sensore di bicchiere pieno dello schiumatoio diventa inaffidabile** — fa scattare falsi allarmi «bicchiere pieno» anche dopo una ricalibrazione. È un limite hardware della sonda a tensione più alta.
>
> **Soluzione consigliata**: aggiungete un [convertitore buck DC-DC LM2596](https://www.amazon.fr/dp/B0FLYNNNW) (~2€) tra il bus della batteria e il solo schiumatoio, regolato a 24,0V in uscita.
>
> <p align="center">
>   <img src="docs/images/lm2596.png" alt="LM2596 DC-DC buck converter" width="200">
> </p>
>
> Collegatelo al connettore IP68 dello schiumatoio (solo pin 1+3). Poi ricalibrate il sensore del bicchiere con l'app ReefBeat, l'integrazione [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) o la [ha-reef-card](https://github.com/Elwinmage/ha-reef-card). ReefWave e ReefRun restano collegate direttamente alla batteria — funzionano bene a 26-27V.

#### ✅ Che cosa si ottiene

- Continuità dell'alimentazione durante le interruzioni (autonomia di ~6-12 h secondo le pompe)
- Nessun intervento necessario quando salta la corrente
- Nessun monitoraggio, nessuna riduzione: le pompe girano al 100 % finché la batteria non è scarica

#### ❌ Limiti

- Nessuna visibilità sullo stato della batteria
- Nessuna gestione della riduzione: la batteria si scarica in fretta e tutto si spegne di colpo
- Rischio di scariche profonde ripetute → invecchiamento accelerato

---

### Livello 2 — Montaggio normale *(consigliato)*


<p align="center">
  <img src="docs/images/level2.png" alt="level2">
</p>

> **Obiettivo**: aggiungere il monitoraggio della batteria in tempo reale, il rilevamento automatico delle interruzioni e la riduzione progressiva delle pompe in base al SoC. È il livello **consigliato** per un'installazione permanente.

#### 📦 Hardware aggiuntivo (oltre al livello 1)

| Componente | Modello suggerito | Prezzo indicativo |
|---|---|---|
| ![INA226](docs/images/ina226.png) **Modulo INA226 0-36V/20A** (shunt da 2 mΩ a bordo) | [Fasizi INA226 20A](https://www.amazon.fr/dp/B0B7MYYT2V) | ~14 € |
| ![Pi](docs/images/rpi.png) **Raspberry Pi 3 B+** (o più recente) | [Pi 3 B+ 1GB su Kubii](https://www.kubii.com/fr/cartes-nano-ordinateurs/2119-raspberry-pi-3-modele-b-1-gb-kubii-5056561800318.html) | ~40 € |
| microSD da 16 GB classe 10 + alimentatore USB per la Pi | — | ~15 € |
| Convertitore DC-DC 24V → 5V 3A per la Pi | Regolatore buck | ~8 € |
| ![Finder](docs/images/finder.png) **Relè Finder 40.61.8.230.4000** (bobina a 230V, 1 NA/NC) | [Finder 40.61](https://www.amazon.fr/dp/B003A611AE) | ~12 € |
| ![Support](docs/images/support.png) **Zoccolo DIN Finder 95.95.3** | [Finder 95.95.3](https://www.amazon.fr/dp/B0018L99AC) | ~8 € |
| Guida DIN da 35 mm (10 cm) + piccola cassetta elettrica | — | ~15 € |

**Budget aggiuntivo: ~112 €** — **Budget complessivo del livello 2: ~402 €**

#### 🔌 Schema di cablaggio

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

#### 📝 Dettagli del cablaggio

**Cablaggio dello shunt INA226** (il punto più importante):

Il modulo INA226 deve essere **in serie sul polo + della batteria**, tra la batteria e tutti i carichi. È ciò che gli permette di misurare la corrente netta in ingresso e in uscita.

```
Battery (+) ──► [IN+ shunt INA226 IN−] ──► Bus + 24V ─┬─► Charger (output)
                                                        ├─► DC-DC to Pi
                                                        ├─► ReefRun
                                                        ├─► ReefWave
                                                        └─► DC Skimmer

Battery (−) ──────────────────────────► Bus − (common)
```

Lo shunt vede:
- **corrente positiva** = la batteria si scarica (alimenta i carichi)
- **corrente negativa** = la batteria si carica (dal caricabatterie)

**Cablaggio del relè di rilevamento delle interruzioni**:

Il Finder 40.61.8.230 è un **rilevatore di assenza della tensione di rete**: la sua bobina è alimentata a 230V e i suoi contatti NA/NC commutano quando manca la rete.

| Morsetto dello zoccolo 95.95.3 | Collegamento |
|---|---|
| A1 | Fase 230V |
| A2 | Neutro 230V |
| 11 (comune) | GND della Pi (Pin 39) |
| 12 (NC) | Pin 37 della Pi (GPIO 26, con pull-up interno) |

Rete presente → bobina eccitata → contatto NC aperto → il GPIO legge 1 (portato a 3,3V).
Interruzione → la bobina si diseccita → il contatto NC si chiude → GPIO portato a GND, legge 0.

**Collegamenti Pi → INA226** (4 fili):

| GPIO della Pi | INA226 |
|---|---|
| Pin 1 (3.3V) | VCC |
| Pin 6 (GND) | GND |
| Pin 3 (GPIO 2 SDA) | SDA |
| Pin 5 (GPIO 3 SCL) | SCL |

#### ✅ Che cosa si ottiene

- **Monitoraggio in tempo reale**: tensione, corrente e potenza della batteria, SoC tramite conteggio dei coulomb
- **Rilevamento delle interruzioni in < 1 secondo** grazie al relè
- **Riduzione automatica**: le ReefWave scendono al 70 %, poi al 50 %, poi al 10 % man mano che cala il SoC; lo schiumatoio si spegne in modalità sopravvivenza; ecc.
- **Istantanee della configurazione**: al momento dell'interruzione, la configurazione originale delle pompe viene salvata su disco; al ritorno della corrente viene ripristinata identica
- **Buffer MQTT**: mentre HA non è raggiungibile (quasi sempre, in una vera interruzione), le misure vengono salvate in locale e reinviate quando torna il broker → si ottiene la **curva di scarica completa** in HA
- **Failover di rete**: se cade anche il router Wi-Fi, la Pi passa in modalità hotspot per restare raggiungibile

---

### Livello 3 — Montaggio avanzato

<p align="center">
  <img src="docs/images/level3.png" alt="level3">
</p>

> **Obiettivo**: aggiungere il monitoraggio remoto del caricabatterie, un interruttore magnetotermico connesso per **prove di scarica programmate** e un ripiego 4G LTE per le notifiche quando tutte le reti sono fuori servizio.
>
> Le tre aggiunte di questo livello sono **indipendenti** — potete installarne qualsiasi combinazione:

| Aggiunta | Scopo | Installabile da sola? |
|---|---|---|
| 🔌 **Caricabatterie Victron BLE** | Caricabatterie silenzioso + stato del caricabatterie in HA | ✅ Sì |
| ⚡ **Interruttore connesso** | Prove di scarica automatizzate da HA | ✅ Sì |
| 📶 **Modulo 4G LTE** | Notifiche + accesso al cloud ReefBeat quando il Wi-Fi è fuori servizio | ✅ Sì |

#### 📦 Hardware aggiuntivo (oltre al livello 2)

| Componente | Modello suggerito | Prezzo indicativo |
|---|---|---|
| ![Charger BLE](docs/images/chargeur.png) **Victron Blue Smart IP22 24/12** *(sostituisce il caricabatterie Kepworth — silenzioso + BLE)* | [Victron Blue Smart IP22 24/12](https://www.amazon.fr/dp/B08P4Z8NL6) | ~155 € |
| ![Circuit breaker](docs/images/disjoncteur.png) **Interruttore magnetotermico Wi-Fi connesso da 16A con misuratore** | [Tongou TO-Q-SY1-JWT](https://www.amazon.fr/dp/B08ND2RGX8) | ~30 € |
| ![SIM7600G-H](docs/images/sim7600g-h.png) **HAT 4G SIM7600G-H** *(consigliato — integrato sulla Pi, RNDIS)* | [Kubii SIM7600G-H HAT](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) | ~75 € |
| ![DC-DC 5V](docs/images/dcdc-5v.png) **Modulo DC-DC 24V→5V 5A** *(necessario con l'HAT SIM7600 — la sola USB della batteria non riesce ad alimentare entrambi)* | [DC-DC Buck 9-36V to 5.2V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) | ~2.50 € |

*Oppure, in alternativa al SIM7600:*

| Componente | Modello suggerito | Prezzo indicativo |
|---|---|---|
| ![Huawei E3372h](docs/images/huawei-e3372h-320.png) **Chiavetta USB 4G Huawei E3372h-320** *(plug and play, nessuna alimentazione aggiuntiva)* | [Huawei E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) | ~40 € |
| **Tethering USB da uno smartphone** *(nessun hardware aggiuntivo, telefono alimentato dalla USB della RPi)* | — | 0 € |

**Budget aggiuntivo massimo: ~262 €** (tutte e tre con SIM7600) — **Budget complessivo del livello 3: ~664 €**

#### 🔌 Schema di cablaggio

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

#### 📝 Dettagli

**Interruttore Tongou TO-Q-SY1-JWT**:

Un interruttore modulare da guida DIN comandato via Wi-Fi (protocollo Tuya, integrabile in HA tramite [Local Tuya](https://github.com/rospogrigio/localtuya) o l'integrazione ufficiale Tuya Cloud). Fornisce inoltre misure in tempo reale di kWh / V / A — utili per verificare che il caricabatterie passi a batteria quando si simula un'interruzione.

**Cablaggio**: l'interruttore va installato **subito a monte** del caricabatterie Victron e del relè Finder. Quando lo spegnete da HA, è esattamente come una vera interruzione di corrente:

- Il caricabatterie smette di erogare
- Il relè Finder vede l'assenza di tensione → il contatto commuta
- La Pi vede l'interruzione tramite il GPIO e avvia subito la riduzione

**Caricabatterie Victron Blue Smart IP22 24/12 (con BLE)**:

Sostituisce il caricabatterie Kepworth fornito con la batteria. Oltre ad aggiungere il Bluetooth Low Energy, **è nettamente più silenzioso**: raffreddamento passivo a basso carico, la ventola parte solo a piena carica sopra gli 8A. Ideale se il sistema è installato in una zona giorno.

Pubblica in HA:
- Stato del caricabatterie (`storage` / `bulk` / `absorption` / `float`)
- Tensione e corrente di uscita in tempo reale
- Codici di errore (surriscaldamento, tensione della batteria fuori intervallo…)

Configurazione: recuperate la **chiave di cifratura** dall'app VictronConnect (Settings → Product Info → Instant Readout → «Show») e inseritela nella procedura guidata di configurazione.

**HAT 4G SIM7600G-H** *(consigliato)*:

<p align="center">
  <img src="docs/images/sim7600g-h.png" alt="SIM7600G-H 4G HAT" width="300">
</p>

L'[HAT SIM7600G-H](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) (~75€) si collega alla Raspberry Pi tramite USB. LTE Cat4 a 150 Mbps, bande globali, con posizionamento GNSS.

La procedura guidata lo configura automaticamente in **modalità RNDIS** — il modulo appare come un'interfaccia di rete USB (`usb0`) con DHCP. Dopo la configurazione iniziale non servono PPP, QMI né comandi AT per i dati.

**Prima configurazione** (gestita dalla procedura guidata):
1. Configurare l'APN: `AT+CGDCONT=1,"IP","your_apn"`
2. Passare a RNDIS: `AT+CUSBPIDSWITCH=9011,1,1`
3. Il modulo si riavvia → compare `usb0` con IP via DHCP

Dopo la configurazione iniziale, il modulo si avvia automaticamente in modalità RNDIS a ogni avvio della RPi — in piena autonomia.

> ⚡ **Nota sull'alimentazione**: la porta USB integrata della batteria può alimentare la sola Pi (~2,1A), ma **non la Pi e l'HAT SIM7600 insieme**. Con il SIM7600, alimentate la RPi via USB attraverso un [modulo buck DC-DC 24V→5V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) (~2.50€) collegato al bus +24V della batteria.

**Prova:** `python3 test_sim7600.py` esegue una diagnostica completa (seriale, SIM, segnale, rete, connettività).

**Monitoraggio LTE**: ogni 10 minuti (configurabile), il sistema interroga il modem con comandi AT e pubblica in HA: potenza del segnale (dBm), qualità del segnale, operatore, tipo di rete (4G/3G/2G), stato della SIM, modello del modem, firmware, IMEI, IP e stato della connettività.

##### Alternativa Huawei E3372h-320

<p align="center">
  <img src="docs/images/huawei-e3372h-320.png" alt="Huawei E3372h-320" width="300">
</p>

L'[E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) (~40€) è una soluzione plug and play più semplice. Basta inserirlo nella porta USB della Pi con una SIM attiva — crea un'interfaccia Ethernet virtuale (`eth1`), senza alcuna configurazione. Interfaccia web HiLink su `http://192.168.8.1`.

> 🔑 **PIN della SIM**: durante la configurazione, la procedura guidata rileva se la SIM richiede un PIN, lo inserisce e propone di **disattivarlo in modo permanente**. Vivamente consigliato — altrimenti il modem non può riconnettersi dopo un ciclo di alimentazione.

##### Alternativa con tethering USB

Se non volete acquistare un modem, potete usare uno **smartphone collegato via USB** come modem 4G/5G. Attivate il tethering USB sul telefono (Impostazioni → Rete → Hotspot → Tethering USB), collegatelo alla RPi e la procedura guidata lo rileverà. Il telefono è alimentato via USB dalla RPi (che è a batteria), quindi resta carico durante l'interruzione.

**Gateway internet 4G per i dispositivi ReefBeat** *(tutte e tre le opzioni LTE)*: quando l'hotspot della RPi è attivo, la RPi fa da router NAT — inoltra sul 4G il traffico internet dei dispositivi ReefBeat (connessi all'hotspot). L'**app mobile Red Sea continua a funzionare** durante un'interruzione di corrente.

#### ✅ Che cosa si ottiene

- **Controllo remoto della rete elettrica** che alimenta la batteria, da HA
- **Prove di scarica programmate**: vedere la [sezione sul blueprint](#-blueprint-di-prova-automatica-della-batteria)
- **Visibilità completa sul caricabatterie** (modalità, corrente, errori)
- **Misura del consumo totale** in kWh tramite l'interruttore Tongou
- **Notifiche anche quando tutto è fuori servizio** grazie al 4G LTE
- **L'app mobile Red Sea continua a funzionare** durante le interruzioni (gateway 4G)
- **Telemetria LTE in HA** — segnale, operatore, tipo di rete, stato della SIM, IMEI

---

### Aumentare l'autonomia

<p align="center">
  <img src="docs/images/level3_upgraded.png" alt="level3_upgraded">
</p>

> **Obiettivo**: raddoppiare (o più) la capacità della batteria per interruzioni più lunghe.

Il metodo più semplice e più sicuro è aggiungere una o più **batterie identiche in parallelo**. Le batterie LiFePO₄ con BMS interno (come la Kepworth 24V 60Ah) supportano nativamente il funzionamento in parallelo.

#### 📦 Hardware per ogni batteria aggiuntiva

| Componente | Prezzo indicativo |
|---|---|
| 1× batteria LiFePO₄ 24V 60Ah identica | ~260 € |
| 2× cavi di interconnessione da 2,5 mm² (50 cm rosso + 50 cm nero, crimpati) | ~10 € |
| 1× **fusibile da 15A** in linea (uno per ogni batteria aggiuntiva) | ~3 € |

**Budget per ogni +60 Ah: ~273 €**

#### 🔌 Schema di cablaggio in parallelo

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

#### 📝 Regole importanti

1. **Solo batterie identiche**: stessa marca, stesso modello, idealmente stessa età. Mescolare batterie di capacità o età diverse sovraccarica la più debole → invecchiamento accelerato.
2. **Bilanciamento iniziale**: prima di collegarle in parallelo, caricate ogni batteria separatamente al 100 % e verificate che siano alla stessa tensione (±0,1V). Altrimenti l'equalizzazione avverrà con una corrente elevata tra le batterie → rischio di fondere i capicorda.
3. **Cavi della stessa sezione**: se una batteria ha un cavo più lungo o più sottile, si scaricherà di meno → squilibrio permanente.
4. **Un fusibile per batteria**, non un unico fusibile comune: se una batteria si guasta, viene isolata solo quella.
5. **Nessuna modifica allo shunt INA226**: resta sul bus comune e vede la corrente **totale** delle due batterie — esattamente ciò che serve per il SoC.

#### 📊 Capacità complessive e autonomie stimate

Per una configurazione tipica (2× ReefWave 45 + 1× ReefRun 12000 + DC Skimmer + Pi):

| Configurazione | Capacità utile | Autonomia desiderata di 24 h |
|---|---|---|
| 1× 60 Ah | 1228 Wh | raggiungibile (32 h stimate) |
| 2× 60 Ah | 2457 Wh | ampia (oltre 60 h stimate) |
| 3× 60 Ah | 3686 Wh | di lusso (oltre 90 h) |

> ⚠️ Rieseguite la procedura guidata `configure.py` dopo aver aggiunto una batteria per aggiornare la capacità totale in `config.json`. Il calcolo degli scenari ne terrà conto automaticamente.

---

## ⚙️ Configurazione

La procedura guidata `configure.py` è interattiva e bilingue (FR/EN secondo la lingua di sistema). Vi accompagna attraverso diversi passaggi:

1. **Rete** — conferma dell'SSID del Wi-Fi (letto da NetworkManager)
2. **Rilevamento dei dispositivi ReefBeat** — scansione automatica della sottorete, selezione dei dispositivi da proteggere
3. **Rilevamento delle interruzioni** — GPIO del relè (consigliato) o monitoraggio della corrente
4. **Batteria** — capacità del pacco (Ah)
5. **Monitoraggio** — INA226 (obbligatorio, rilevato automaticamente sull'I2C) + Victron BLE (facoltativo)
6. **Modalità di backup** — a scelta tra:
   - **Auto** (consigliata): fissate un'autonomia desiderata, la procedura rileva la Pi, chiede i carichi ausiliari e calcola i livelli di SoC e le intensità ottimali
   - **Semplice**: un'unica velocità di backup per tutto
7. **MQTT** — parametri di connessione a Home Assistant
8. **Notifiche push** — topic ntfy.sh + ripiego 4G LTE (E3372h o tethering) + gateway NAT
   Poi la **sorveglianza della modalità Poseidon**, facoltativa
9. **Riavvio programmato** — riavvio automatico della RPi tramite cron (saltato se si è a batteria)
10. **Intervallo di interrogazione**

Il risultato viene salvato in `config.json` e può essere modificato a mano se necessario.

---

## 🏠 Home Assistant

### Sensori pubblicati automaticamente

Tutti i sensori compaiono automaticamente in HA una volta pubblicate le configurazioni di discovery MQTT.

| Sensore | Descrizione |
|---|---|
| `sensor.reef_battery_voltage` | Tensione della batteria (V) |
| `sensor.reef_battery_current` | Corrente (A, + = scarica) |
| `sensor.reef_battery_power` | Potenza (W) |
| `sensor.reef_battery_soc` | Stato di carica (%) |
| `sensor.reef_battery_power_state` | mains / battery |
| `sensor.reef_battery_pump_intensity` | Intensità media delle pompe (%) |
| `sensor.reef_battery_runtime` | Autonomia stimata (h) — mostra sempre «se la corrente mancasse adesso» |
| `sensor.reef_battery_outage_duration` | Durata dell'interruzione in corso (min) |
| `sensor.reef_battery_network_mode` | client / rejoin / hotspot |
| `sensor.reef_battery_monitor_source` | ina226 |

**Se Victron BLE è configurato** (livello 3):

| Sensore | Descrizione |
|---|---|
| `sensor.reef_battery_charger_voltage` | Tensione di uscita del caricabatterie (V) |
| `sensor.reef_battery_charger_current` | Corrente di uscita del caricabatterie (A) |
| `sensor.reef_battery_charger_state` | bulk / absorption / float / storage |
| `sensor.reef_battery_charger_error` | no_error / … |
| `sensor.reef_battery_charger_power` | Potenza di uscita del caricabatterie (W) |

**Marcatori stabili.** Ogni sensore di misura qui sopra porta un attributo `reef_role` (`battery_power`, `battery_soc`, `power_state`, `runtime`, `charger_power`…): [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) e il blueprint di prova della batteria trovano le entità grazie a esso, quindi rinominare un'entità in Home Assistant non rompe nulla. Il sensore dell'intensità delle pompe porta inoltre un attributo `controllers` che elenca le pompe pilotate da questo servizio (nome del dispositivo, id hardware e canale di una pompa ReefRun): la scheda mostra quelle pompe nella vista dei flussi di energia e segue l'elenco dopo che `configure.py` è stato rieseguito e il servizio riavviato.

**Se il 4G LTE è configurato** (livello 3):

| Sensore | Descrizione |
|---|---|
| `sensor.reef_battery_lte_signal` | Potenza del segnale (dBm) |
| `sensor.reef_battery_lte_signal_quality` | Qualità del segnale (scala RSSI 0-31) |
| `sensor.reef_battery_lte_operator` | Nome dell'operatore (ad es. Orange F) |
| `sensor.reef_battery_lte_network_type` | Tipo di rete (LTE/HSPA+/EDGE/GSM) |
| `sensor.reef_battery_lte_sim_status` | Stato della SIM (ready/pin_required/absent) |
| `sensor.reef_battery_lte_connected` | Internet raggiungibile via 4G (ON/OFF) |
| `sensor.reef_battery_lte_ip` | Indirizzo IP dell'interfaccia LTE |
| `sensor.reef_battery_lte_model` | Modello del modem |
| `sensor.reef_battery_lte_manufacturer` | Produttore del modem |
| `sensor.reef_battery_lte_firmware` | Versione del firmware del modem |
| `sensor.reef_battery_lte_imei` | IMEI del modem |

I sensori LTE vengono aggiornati ogni 10 minuti (configurabile con `lte_monitor.check_interval_min` in `config.json`).

### Buffer MQTT

Durante un'interruzione, HA e il broker MQTT sono quasi sempre non disponibili (dipendono dalla stessa rete elettrica). Il servizio scrive tutte le misure in `/var/lib/reefbeat-energy-backup/mqtt/messages.jsonl` e le reinvia automaticamente quando torna il broker → si ottiene la curva completa a posteriori, senza buchi.

Configurazione facoltativa in `config.json`:

```json
"mqtt": {
  "buffer_dir": "/var/lib/reefbeat-energy-backup/mqtt",
  "buffer_retention_days": 7
}
```

---

## 🔀 Failover di rete — flusso completo

Quando viene rilevata un'interruzione di corrente e il router di casa cade, ecco la sequenza completa:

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

## 📱 Notifiche push (ntfy.sh)

Ricevete gli avvisi direttamente sul telefono senza Home Assistant, con il servizio gratuito [ntfy.sh](https://ntfy.sh).

**Messa in opera:**
1. Installate l'app ntfy ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [iOS](https://apps.apple.com/app/ntfy/id1625396347))
2. Iscrivetevi al vostro topic (configurato durante la procedura guidata)
3. È tutto — le notifiche vengono inviate automaticamente quando manca la corrente

**Eventi notificati** (solo durante le interruzioni):
- ⚡ Interruzione di corrente rilevata (con SoC e autonomia stimata)
- ✅ Corrente ripristinata (con la durata dell'interruzione)
- 🟡🟠🔴 Cambi di livello delle pompe (eco → sopravvivenza → critico)
- 🚨 Batteria a livello critico (avvisi ripetuti ogni 60 s)
- 📡 Stato del failover di rete

**Priorità:** interruzione = `high` (suono), critico = `urgent` (allarme persistente), informazioni = `default` (silenzioso)

**Prova dalla riga di comando:**

```bash
python3 test_notif.py                     # Simple test
python3 test_notif.py --type outage       # Simulate power outage
python3 test_notif.py --type critical     # Simulate critical battery (alarm)
python3 test_notif.py --type restored     # Simulate power restored
python3 test_notif.py --lte              # Force send via 4G modem
python3 test_notif.py --message "Hello"   # Custom message
```

---

## 🔱 Sorveglianza della modalità Poseidon

La [modalità Poseidon](https://github.com/Elwinmage/ha-reefbeat-component/blob/main/doc/it/poseidon.it.md#modalità-poseidon) punta i vostri dispositivi ReefBeat verso un relay MQTT all'interno di Home Assistant. Se quel relay si guasta, i dispositivi perdono il cloud Red Sea. Questo servizio osserva il relay dall'esterno e riporta i dispositivi sul broker Red Sea.

| Situazione | Che cosa fa |
|---|---|
| Il relay risponde e almeno un dispositivo scambia dati con Red Sea | Nulla: tiene aggiornato l'elenco dei dispositivi e le loro chiavi |
| Nulla in modalità Poseidon | Nulla |
| Nessuna risposta, o nessun traffico | Notifica, poi ricontrolla dopo `retry_delay_min` |
| Ancora in errore, broker Red Sea raggiungibile | **Tutti** i dispositivi tornano in modalità normale, poi una notifica che li elenca |
| Ancora in errore, broker Red Sea non raggiungibile | Nulla, i dispositivi non vengono toccati: Internet non è disponibile |
| L'hotspot sta per avviarsi | Prima tutti i dispositivi tornano in modalità normale, senza alcun controllo: sull'hotspot non possono raggiungere il relay. I controlli restano in pausa finché l'hotspot non si ferma |

Un dispositivo in manutenzione non fa mai commutare gli altri: basta che un dispositivo parli. Nel peggiore dei casi i dispositivi tornano circa 20 minuti dopo un guasto, il che lascia spazio a un riavvio di Home Assistant. La sorveglianza non attiva mai la modalità Poseidon: lo rifate voi da Home Assistant, una volta riparato.

### Messa in opera

`python3 configure.py` lo chiede, oppure modificate `config.json`:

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

`port` e `key` provengono da *Poseidon > Configura > Impostazioni di Poseidon* in Home Assistant. Provateli con:

```bash
python3 poseidon_watchdog.py --config config.json status
```

Poi riavviate il servizio. La cache contiene le chiavi dei vostri dispositivi, perciò viene scritta leggibile dal solo proprietario. `config.json` contiene la chiave della sorveglianza: tenetelo privato.

> [!NOTE]
> Un'installazione aggiornata da una versione precedente ha bisogno del pacchetto `cryptography`: `pip3 install --break-system-packages cryptography`. Senza di esso la sorveglianza resta disattivata e il log lo dice.

> [!NOTE]
> Solo i dispositivi del backup possono unirsi all'hotspot (whitelist MAC). Un dispositivo in modalità Poseidon che non è raggiungibile prima del suo avvio, e che non è nel vostro elenco di backup, resta sul relay finché non torna la rete di casa; la notifica lo nomina.

Per sorvegliare il relay senza l'hardware di backup energetico, eseguite il modulo da solo su qualsiasi macchina con Python e `cryptography`: `python3 poseidon_watchdog.py --config config.json run`.

---

## 🤖 Blueprint di prova automatica della batteria

> **Disponibile solo con il livello 3** (richiede l'interruttore Tongou).

Questo blueprint Home Assistant avvia periodicamente una **vera prova di scarica**: apre l'interruttore di rete per 40 minuti, osserva la curva di scarica e la confronta con la previsione calcolata dallo scenario.

### Come funziona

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

### Installazione del blueprint

1. In Home Assistant, andate in **Impostazioni → Automazioni e scenari → Progetti**
2. Fate clic su **Importa progetto** (in basso a destra)
3. Incollate questo URL:
   ```
   https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/refs/heads/main/blueprints/reef_battery_test.yaml
   ```
4. Fate clic su **Anteprima** e poi su **Importa progetto**
5. Andate in **Automazioni → Crea automazione → Crea dal progetto**
6. Selezionate **reefbeat⚡Backup — Battery Test**
7. Compilate: pianificazione, persona, servizio di notifica, interruttore del magnetotermico, sensori di SoC/tensione/potenza, capacità della batteria, durata della prova, tolleranza, soglia di tensione di emergenza

### Precauzioni importanti

⚠️ **Non avviate mai una prova quando in casa non c'è nessuno**: se la batteria è in cattive condizioni o lo scenario è calibrato male, la prova potrebbe portare all'arresto totale delle pompe oltre i 40 minuti. Una persona deve poter intervenire manualmente.

⚠️ **Primo utilizzo**: fate prima una prova **manuale** (abbassate a mano l'interruttore per 5-10 min) per verificare che tutto il sistema reagisca correttamente, prima di programmare prove automatiche da 40 min.

⚠️ **Orario**: evitate le ore in cui date da mangiare a pesci e coralli. Scegliete una fascia tranquilla.

---

## 📁 Struttura del progetto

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

## 🔧 Strumenti da riga di comando

| Comando | Descrizione |
|---------|-------------|
| `python3 configure.py` | Riconfigurare (rieseguire la procedura guidata) |
| `python3 test_reefbeat.py` | Provare la comunicazione con i dispositivi ReefBeat |
| `python3 test_reefbeat.py --read` | Leggere lo stato attuale di tutti i dispositivi |
| `python3 test_reefbeat.py --test-all` | Ciclo di prova completo (leggere → modificare → verificare → ripristinare) |
| `python3 test_sim7600.py` | Provare il modulo 4G SIM7600G-H (seriale, SIM, segnale, connettività) |
| `python3 test_notif.py` | Provare le notifiche push |
| `python3 update.py` | Cercare aggiornamenti |
| `python3 update.py --install` | Installare l'aggiornamento disponibile |
| `python3 ble_scan.py` | Cercare i dispositivi Victron BLE |
| `python3 setup.py --check` | Verificare le dipendenze e l'hardware |

---

## ⏰ Riavvio programmato

La procedura guidata può impostare un riavvio automatico della RPi tramite cron per prevenire problemi di stabilità a lungo termine (perdite di memoria, processi zombie). Il riavvio viene **saltato automaticamente se il sistema è a batteria** — prima di riavviare controlla il GPIO del relè.

Esempio di configurazione (tramite la procedura guidata):
- Intervallo: ogni giorno (configurabile da 1 a 30 giorni)
- Ora: 01:00 (qualsiasi HH:MM)
- Job cron: `/etc/cron.d/reefbeat-reboot`
- Script di controllo: `/usr/local/bin/reefbeat-reboot-check.sh`

Per disattivarlo manualmente:

```bash
sudo rm /etc/cron.d/reefbeat-reboot
```

---

## 🔄 Aggiornamenti

### Da Home Assistant

Un'entità `update` compare automaticamente in HA (`update.reef_battery_update`). Mostra la versione attuale e l'ultima disponibile, con un pulsante **Installa** quando c'è un aggiornamento — proprio come qualsiasi componente aggiuntivo di HA.

Il servizio controlla GitHub ogni 6 ore (configurabile). Dopo il clic su «Installa», l'aggiornamento viene scaricato, config.json viene salvato in copia e il servizio si riavvia automaticamente.

### Dalla riga di comando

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

## 🔌 Power Flow Card Plus (plancia facoltativa)

> [!TIP]
> [ha-reef-card](https://github.com/Elwinmage/ha-reef-card/blob/main/doc/it/energybackup.it.md#backup-energetico) disegna questa vista da sola: niente YAML, nessun sensore template. La configurazione manuale qui sotto serve solo per una plancia personalizzata.

<p align="center">
  <img src="docs/images/power-flow-card.png" alt="Powerflow Card center">
</p>

Potete visualizzare i flussi di energia del sistema a batteria in una plancia di Home Assistant con [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) (*Impostazioni > Marketplace*).

La scheda mostra in tempo reale i flussi di energia tra la rete (mains), la batteria e ciascuna pompa (pompe di movimento ReefWave, pompa di risalita ReefRun, DC Skimmer), con icone dinamiche che cambiano secondo lo stato della pompa.

> 💡 **Con [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) non c'è nulla di ciò che segue da scrivere a mano.** Scegliete il dispositivo `Reef Battery Backup` nella scheda: trova i sensori del servizio e le vostre pompe e configura Power Flow Card Plus da sola (Power Flow Card Plus deve comunque essere installata; la scheda vi rimanda a essa quando manca). La configurazione manuale qui sotto è per una plancia senza ha-reef-card.

#### Sensori template per i nodi delle pompe

Aggiungete questi sensori template al vostro `configuration.yaml` per aggregare le velocità delle pompe per la Power Flow Card. Adattate gli ID delle entità ai vostri dispositivi:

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

#### Icone dinamiche tramite `config-template-card`

`power-flow-card-plus` supporta solo un'icona statica per ogni nodo `individual` ([discussione n. 355](https://github.com/flixlix/power-flow-card-plus/discussions/355)). Per cambiare le icone secondo lo stato della pompa (`redsea:gyre-off/min/med/max`, `redsea:pump-on/off`, `redsea:skimmer-on/off`), avvolgete la scheda con [`config-template-card`](https://github.com/iantrich/config-template-card) (*Impostazioni > Marketplace*): l'involucro rivaluta le variabili `${...}` ogni volta che un'entità elencata cambia stato e passa la configurazione finale alla scheda figlia.

Esempio completo e funzionante (adattate gli ID delle entità ai vostri dispositivi):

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

Note sui valori:

- **Batteria**: `sensor.reef_battery_backup_puissance` è positivo mentre la batteria si scarica, che è ciò che Power Flow Card Plus si aspetta da un'unica entità batteria. **Non** impostate `invert_state: true`: carica e scarica verrebbero scambiate e il nodo dell'acquario resterebbe a 0 W durante un'interruzione.
- **Rete**: l'entità `grid` deve essere una potenza in W. `sensor.reef_battery_backup_puissance_chargeur` esiste solo con un caricabatterie Victron (livello 3); senza, omettete il blocco `grid`. Il caricabatterie alimenta sia la batteria sia le pompe, quindi la scheda mostra `potenza del caricabatterie − carica della batteria` sul nodo dell'acquario.
- **Topologia** (Power Flow Card Plus 0.5.0 e successive): `topology: battery_hub` corrisponde al cablaggio di questo backup, in cui la batteria sta sul bus tra il caricabatterie e le pompe (un UPS in continua: ogni carico passa dalla batteria). La scheda disegna allora rete → batteria → acquario, e mai un filo rete → acquario che scavalchi la batteria. Le versioni precedenti ignorano l'opzione e disegnano la disposizione `standard`. Non usate `isolated_battery`: rimuove il filo rete ↔ batteria, che è quello usato dal caricabatterie.
- **Acquario**: il valore del nodo `home` è calcolato dalla scheda. La sua `entity` (il contatore dell'energia consumata) è soltanto ciò che si apre con un clic sul nodo.
- **Pompe ReefRun**: le entità `number` della velocità sono usate direttamente; per esse non serve alcun sensore template.

> 💡 Le icone `redsea:gyre-*`, `redsea:pump-*` e `redsea:skimmer-*` provengono dal pacchetto di icone personalizzate di [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component).

---

## ⚠️ Importante: ReefWave e sincronizzazione con il cloud

> **Le ReefWave sono «schiave del cloud»** — sono gli unici dispositivi ReefBeat comandati dal cloud Red Sea anziché in locale.

Quando reefbeat⚡Backup modifica il programma delle onde di una ReefWave durante un'interruzione (riduzione dell'intensità, passaggio al flusso uniforme), usa l'**API HTTP locale**, che funziona perfettamente — il dispositivo cambia comportamento all'istante.

Tuttavia, **il cloud Red Sea e l'app mobile non sono al corrente di questa modifica**. Il cloud continua a credere che la ReefWave stia eseguendo la sua programmazione originale. Ciò significa:

**Durante un'interruzione:**
- ✅ La ReefWave funziona fisicamente all'intensità ridotta (l'API locale funziona)
- ✅ Home Assistant vede lo stato corretto (lo legge direttamente dal dispositivo)
- ⚠️ L'app mobile ReefBeat mostra la vecchia programmazione (la legge dal cloud)

**Quando torna la corrente:**
- ✅ reefbeat⚡Backup ripristina il programma delle onde originale dalla sua istantanea
- ✅ Il dispositivo, Home Assistant e l'app mobile tornano sincronizzati
- ✅ Nessun intervento manuale necessario

**In pratica**, non è un problema: durante un'interruzione non si gestiscono i programmi delle onde dall'app. Ciò che conta è che le pompe funzionino fisicamente alla giusta intensità e che tutto venga ripristinato correttamente al ritorno della corrente.

> 💡 Questo limite riguarda solo la ReefWave. Le ReefRun (pompe di risalita, schiumatoi) sono comandate in locale e restano sempre sincronizzate con l'app.

---

## 🐛 Risoluzione dei problemi

Problemi comuni:

- `Failed to add edge detection` → installate `python3-rpi-lgpio`
- L'INA226 legge `0.000A` → verificate che lo shunt sia cablato in serie
- Victron `'Scanner' has no attribute 'scan'` → versione di `victron-ble` incompatibile
- Mancano i sensori della discovery MQTT → verificate le credenziali e `base_topic`
- `runtime_h` mostra `-1.0` → aggiornate all'ultima versione (corretto)

---

## 📜 Licenza

MIT
