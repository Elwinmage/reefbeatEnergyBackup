# reefbeat⚡Backup

> Część [**ekosystemu projektów ReefTech**](https://elwinmage.github.io/reeftank/pl.html)
>
> <a href="https://elwinmage.github.io/elwintech/pl/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> ReefTech to akwarystyczna część [**ElwinTech**](https://elwinmage.github.io/elwintech/pl/) — cały dom w Home Assistant, z animowanym widokiem 3D.
<p align="center">
  <img src="icon.png"  width="50%"/>
</p>

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

# Supported Languages: [<img src="https://flagicons.lipis.dev/flags/4x3/gb.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.md) [<img src="https://flagicons.lipis.dev/flags/4x3/fr.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.fr.md) [<img src="https://flagicons.lipis.dev/flags/4x3/de.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.de.md) [<img src="https://flagicons.lipis.dev/flags/4x3/es.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.es.md) [<img src="https://flagicons.lipis.dev/flags/4x3/it.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.it.md) [<img src="https://flagicons.lipis.dev/flags/4x3/nl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.nl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pt.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pt.md)

---
Samodzielny system monitorowania i zarządzania akumulatorem awaryjnym dla akwariów rafowych Red Sea (ReefWave, ReefRun, DC Skimmer, DC Pump).

<!-- ecosystem:start -->

## Powiązane projekty

Projekty ReefTech uzupełniają się: integracje wprowadzają sprzęt do Home Assistant, karta go wyświetla i steruje nim, a zasilanie awaryjne utrzymuje go w ruchu podczas przerwy w zasilaniu. Każdy działa również samodzielnie.

<p align="center"><a href="https://elwinmage.github.io/reeftank/"><img src="https://raw.githubusercontent.com/Elwinmage/reeftank/main/assets/flower/ecosystem-flower.png" width="480" alt="ReefTech project ecosystem" /></a></p>

<table>
  <tr>
    <th width="100px"></th>
    <th>Projekt</th>
    <th>Rola</th>
    <th>Współpracuje z</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/main/icon.png" width="64" alt="ha-reefbeat-component" /></td>
    <td>🐠<br /><a href="https://github.com/Elwinmage/ha-reefbeat-component"><b>ha-reefbeat-component</b></a></td>
    <td>Urządzenia Red Sea ReefBeat, sterowane lokalnie bez chmury: ReefATO+, ReefControl, ReefControl-Power, ReefDose, ReefLed, ReefMat, ReefRun i ReefWave.<br />blueprint alertów dla nietypowych trybów, kalibracji i niskiego poziomu baterii. <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/refs/heads/main/blueprints/automation/redsea_alerts.en.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled." /></a></td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-aquamedic-component/main/icon.png" width="64" alt="ha-aquamedic-component" /></td>
    <td>🌊<br /><a href="https://github.com/Elwinmage/ha-aquamedic-component"><b>ha-aquamedic-component</b></a></td>
    <td>Pompy Aqua Medic przez chmurowe API Gizwits: pompy cyrkulacyjne EcoDrift i SmartDrift, pompy DC Runner obiegowe i do odpieniacza, pompy dozujące Reefdoser EVO 1, EVO 3 i EVO 5.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-vson-component/main/icon.png" width="64" alt="ha-vson-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-vson-component"><b>ha-vson-component</b></a></td>
    <td>Automatyczne karmniki VSON przez chmurowe API VSON: karmnik WP8621 (karmienie, bateria, alert niskiego poziomu karmy) i generyczne wykrywanie dowolnego innego urządzenia VSON. WP8621 może też działać w pełni lokalnie na ESPHome.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-maintenance-component/main/icon.png" width="64" alt="ha-reef-maintenance-component" /></td>
    <td>🐙<br /><a href="https://github.com/Elwinmage/ha-reef-maintenance-component"><b>ha-reef-maintenance-component</b></a></td>
    <td>Śledzenie czyszczenia i zużycia sprzętu, do którego Home Assistant nie ma dostępu: pompy cyrkulacyjne, pompy obiegowe, odpieniacze, reaktory, wszystko co obsługujesz ręcznie.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-card/main/icon.png" width="64" alt="ha-reef-card" /></td>
    <td>🪸<br /><a href="https://github.com/Elwinmage/ha-reef-card"><b>ha-reef-card</b></a></td>
    <td>Interaktywny widok graficzny każdego urządzenia na pulpicie i jedyny sposób edycji zaawansowanych harmonogramów. Odczytuje trzy integracje przez wspólny kontrakt <code>reef_role</code>, bez konfiguracji po stronie karty. Rysuje też przepływy energii z reefbeatEnergyBackup. Jej karta akwarium ożywia Twój zbiornik dzięki ha-reeftank-component.</td>
    <td>wszystkie cztery integracje oraz ha-reeftank-component dla akwarium</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reeftank-component/main/icon.png" width="64" alt="ha-reeftank-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-reeftank-component"><b>ha-reeftank-component</b></a></td>
    <td>Żywy obraz Twojego zbiornika na pulpicie: Twoje zdjęcie, oświetlone prawdziwymi lampami, z animowanymi rybami i koralowcami oraz Twoimi urządzeniami i encjami. Przechowuje akwaria i ich obsadę, rejestruje karmienia.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reeftank-catalog/main/icon.png" width="64" alt="reeftank-catalog" /></td>
    <td>🐡<br /><a href="https://github.com/Elwinmage/reeftank-catalog"><b>reeftank-catalog</b></a></td>
    <td>Ryby, koralowce i tekstury karty akwarium, pobierane i aktualizowane przez ha-reeftank-component.</td>
    <td>ha-reeftank-component</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reef-colorimeter/main/icon.png" width="64" alt="reef-colorimeter" /></td>
    <td>🧪<br /><a href="https://github.com/Elwinmage/reef-colorimeter"><b>reef-colorimeter</b></a></td>
    <td>Komora wydrukowana w 3D i kamera ESP32-S3, które zamiast oka odczytują kolorymetryczne testy wody (azotany, azotyny, jod…), samodzielnie lub z Home Assistant. Wartości zapisywane w ha-reeftank-component, z trendem i dawką, którą proponuje z nich ReefDose lub Reefdoser EVO w dozowaniu wspomaganym, stosowaną po twoim „tak”.</td>
    <td>ha-reeftank-component, oraz ha-reefbeat-component lub ha-aquamedic-component do dozowania wspomaganego</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-blueprints/main/icon.png" width="64" alt="ha-reef-blueprints" /></td>
    <td>🐬<br /><a href="https://github.com/Elwinmage/ha-reef-blueprints"><b>ha-reef-blueprints</b></a></td>
    <td>Blueprinty automatyzacji wspólne dla całego ekosystemu: zaległe konserwacje znajdowane przez kontrakt <code>reef_role</code>, urządzenia, które przestały odpowiadać, okresowy test grzałek i nadzór przekaźników. Osiem języków.</td>
    <td>wszystkie cztery integracje</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/icon.png" width="64" alt="reefbeatEnergyBackup" /></td>
    <td>⚡<br /><b>reefbeatEnergyBackup</b><br /><i>(to repozytorium)</i></td>
    <td>Zasilanie awaryjne na wypadek przerw w zasilaniu. Pakiet 24V LiFePO₄ sterowany przez Raspberry Pi, ze stopniowym obniżaniem prędkości pomp zależnie od stanu naładowania.</td>
    <td>samodzielnie lub razem z ha-reefbeat-component i ha-reef-card</td>
  </tr>
</table>

Wszystkie są udokumentowane razem na [stronie projektu ReefTech](https://elwinmage.github.io/reeftank/).

<!-- ecosystem:end -->

## ⚡ Funkcje

- **Monitorowanie akumulatora** przez INA226 (I2C, podstawowe) + Victron BLE (opcjonalne uzupełnienie dla stanu ładowarki)
- **Natychmiastowe wykrywanie zaniku zasilania** przez przekaźnik 230 V na GPIO
- **Stopniowe ograniczanie pomp** — poziomy oparte na SoC, wyliczane automatycznie z docelowego czasu pracy
- **Sterowanie dla każdego urządzenia** — każda ReefWave / ReefRun / każdy Skimmer ma własną intensywność na poziom
- **Trzystopniowy failover sieci** — zwykłe Wi-Fi → ponowne łączenie → samodzielny hotspot
- **Powiadomienia push** — przez [ntfy.sh](https://ntfy.sh) (bezpłatnie, bez konta) + zapasowo 4G LTE
- **Brama internetowa 4G** — gdy hotspot jest aktywny, kieruje ruch ReefBeat przez 4G, dzięki czemu aplikacja mobilna Red Sea nadal działa
- **Integracja z Home Assistant** — autowykrywanie MQTT (10 czujników + ładowarka, jeśli jest Victron)
- **Bufor MQTT z ponownym wysyłaniem** — dane z okresu niedostępności HA nigdy nie giną
- **Automatyczne wykrywanie** — podczas konfiguracji przeszukuje sieć w poszukiwaniu urządzeń ReefBeat
- **Nadzór trybu Poseidon** — pilnuje przekaźnika MQTT z [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) i przełącza urządzenia z powrotem w tryb normalny, gdy ten zawiedzie
- **Samoaktualizacja** — sprawdza na GitHubie nowe wersje, encja aktualizacji w HA z przyciskiem „Zainstaluj”
- **Zaplanowany restart** — automatyczny restart RPi przez cron, pomijany przy pracy na akumulatorze
- **Dwujęzyczność** — interfejs FR/EN zależnie od ustawień regionalnych systemu

## 📋 Spis treści

- [Szybka instalacja](#-szybka-instalacja)
- [Poziomy rozbudowy sprzętu](#-poziomy-rozbudowy-sprzętu)
  - [Poziom 1 — Zestaw podstawowy](#poziom-1--zestaw-podstawowy)
  - [Poziom 2 — Zestaw normalny (zalecany)](#poziom-2--zestaw-normalny-zalecany)
  - [Poziom 3 — Zestaw zaawansowany](#poziom-3--zestaw-zaawansowany)
  - [Wydłużanie czasu pracy](#wydłużanie-czasu-pracy)
- [Konfiguracja](#️-konfiguracja)
- [Home Assistant](#-home-assistant)
- [Blueprint testu akumulatora](#-blueprint-automatycznego-testu-akumulatora)
- [Powiadomienia push](#-powiadomienia-push-ntfysh)
- [Nadzór trybu Poseidon](#-nadzór-trybu-poseidon)
- [Struktura projektu](#-struktura-projektu)
- [Rozwiązywanie problemów](#-rozwiązywanie-problemów)

---

## 🚀 Szybka instalacja

```bash
curl -sL https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/install.sh | sudo bash
```

Instalator:

1. Pobiera najnowszą wersję
2. W razie potrzeby włącza I2C na Pi (`raspi-config nonint do_i2c 0`)
3. Instaluje `python3-rpi-lgpio` (zgodne z Pi 5 / jądrem 6.6+) oraz zależności Pythona
4. Uruchamia interaktywny kreator, który:
   - przeszukuje sieć w poszukiwaniu urządzeń ReefBeat
   - pobiera SSID Wi-Fi i adresy MAC Twoich urządzeń
   - automatycznie rozpoznaje model Twojego Raspberry Pi
   - wylicza poziomy SoC z **docelowego czasu pracy** (12 h, 24 h…)
   - konfiguruje akumulator, monitorowanie INA226 + opcjonalnie Victron oraz MQTT
5. Instaluje i włącza usługę systemd
6. Opcjonalnie od razu uruchamia usługę

## 🔄 Zarządzanie usługą

Instalator tworzy usługę systemd o nazwie `reefbeat-energy-backup`:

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

Aby w dowolnej chwili skonfigurować ponownie:

```bash
python3 ~/scripts/reefbeatEnergyBackup/configure.py
sudo systemctl restart reefbeat-energy-backup
```

---

## 🔧 Poziomy rozbudowy sprzętu

System buduje się w trzech poziomach, z których każdy dodaje funkcje. Możesz zacząć od poziomu 1 i stopniowo go rozbudowywać.

### Poziom 1 — Zestaw podstawowy

<p align="center">
  <img src="docs/images/level1.png" alt="level1">
</p>

> **Cel**: zasilać pompy z akumulatora podczas zaników zasilania, bez monitorowania i automatyzacji.

#### 📦 Sprzęt

| Element | Sugerowany model | Cena orientacyjna |
|---|---|---|
| ![Battery](docs/images/batterie.png) **Akumulator LiFePO₄ 24V 60Ah** *(ładowarka 24V/5A w zestawie)* | [Kepworth 24V 60Ah](https://www.amazon.fr/dp/B0F3X3LB9K) | ~260 € |
| ![Jack connector](docs/images/jack.png) **Adapter jack do ReefWave** | Wtyk jack 5,5 × 2,1 mm z wolnymi przewodami | ~5 € |
| ![RSRun connector](docs/images/rsrun.png) **4-pinowe złącze IP68 do ReefRun/Skimmera** | [4-biegunowe złącze IP68](https://fr.aliexpress.com/item/1005009386771716.html) | ~5 € |
| Okablowanie (przewód 2,5 mm² czerwony/czarny, końcówki, koszulka termokurczliwa, bezpiecznik 15A) | — | ~20 € |

**Budżet poziomu 1: ~290 €**

> 🔊 **Uwaga o hałasie**: ładowarka dołączona do akumulatora Kepworth ma aktywny wentylator chłodzący, który jest dość głośny. Jeśli planujesz montaż blisko części mieszkalnej, umieść ją dalej (pralnia, garaż) albo przejdź od razu do [poziomu 3](#poziom-3--zestaw-zaawansowany) z ładowarką Victron Blue Smart, która jest znacznie cichsza (chłodzenie pasywne przy małym ładowaniu).

#### 🔌 Schemat połączeń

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

#### 📝 Jak to działa

Zasada: **akumulator jest włączony szeregowo między ładowarką a odbiornikami**. Ładowarka (w zestawie z akumulatorem Kepworth) stale utrzymuje go naładowanego w trybie podtrzymania (float), a akumulator automatycznie przejmuje zasilanie, gdy zniknie sieć — bez przełącznika i bez pośredniej elektroniki.

- **ReefWave**: używają **wtyku jack 5,5 × 2,1 mm** (plus w środku)
- **ReefRun i DC Skimmer**: używają **wodoszczelnego 4-pinowego złącza IP68** (pompa ma własny regulator, nieregulowane 24V jest w porządku)
- Dołączona ładowarka pozostaje stale podłączona: po pełnym naładowaniu automatycznie przechodzi w tryb podtrzymania

#### 🔌 Jak wykonać przewody

##### ReefWave — jack 5,5 × 2,1 mm

<p align="center">
  <img src="docs/images/jack-polarity.png" alt="Jack polarity +24V center" width="200">
</p>

| Pin | Połączenie |
|-----|------------|
| **Pin środkowy** (wewnątrz) | **+24V** |
| **Tuleja zewnętrzna** | **GND (−)** |

Standardowa polaryzacja z plusem w środku. Przylutuj lub zaciśnij czerwony przewód 2,5 mm² na pinie środkowym, a czarny na tulei.

##### ReefRun / DC Skimmer — 4-pinowe złącze IP68

<p align="center">
  <img src="docs/images/rsrun-pinout.png" alt="IP68 4-pin connector pinout" width="300">
</p>

| Pin | Kolor | Połączenie |
|-----|-------|------------|
| **1** (czerwony) | Czerwony | **+24V** |
| **2** (czerwony) | Czerwony | **+24V** |
| **3** (biały) | Czarny | **GND (−)** |
| **4** (biały) | Czarny | **GND (−)** |

> ⚠️ **Ważne rozróżnienie:**
>
> - **DC Skimmer** (jeden silnik): wystarczy podłączyć **piny 1 i 3** (+24V i GND). Piny 2 i 4 mogą pozostać niepodłączone.
> - **Pompa obiegowa (ReefRun)**: **musisz podłączyć wszystkie 4 piny** — piny 1+2 do +24V, piny 3+4 do GND. Pompa obiegowa pobiera większy prąd i korzysta z obu par pinów, aby rozłożyć obciążenie. Podłączenie tylko 2 pinów może przegrzać złącze.

> 🔴 **KRYTYCZNE — przed podłączeniem do akumulatora sprawdź multimetrem!**
>
> 1. Ustaw multimetr na **napięcie stałe**
> 2. Dotknij sondami pinu 1 (+) i pinu 3 (−) gotowego przewodu
> 3. Podłącz na chwilę do akumulatora
> 4. Sprawdź, czy odczyt wynosi **od +24V do +28V** (nie ujemny!)
> 5. Odwrócona polaryzacja natychmiast **zniszczy** sterownik ReefBeat
>
> **Sprawdź każdy przewód dwa razy przed pierwszym użyciem. Drugiej szansy nie ma.**

> ⚠️ **Bezpieczeństwo**: **bezpiecznik 15A** na biegunie + akumulatora, zaraz za akumulatorem, jest obowiązkowy. Ta wartość odpowiada obciążalności przewodu 2,5 mm² (maks. ~16A) i zostawia wygodny zapas względem typowego szczytowego poboru ~9A (2× ReefWave 45 + ReefRun 12000 + Skimmer + Pi). W razie zwarcia po stronie odbiorników to on ratuje akumulator (i Twój dom).

> 🔧 **Problem z czujnikiem pełnego kubka w DC Skimmerze**: przy zasilaniu z akumulatora LiFePO₄ (26-27V zamiast pierwotnych 24V) **czujnik pełnego kubka odpieniacza staje się zawodny** — wywołuje fałszywe alarmy „kubek pełny” nawet po ponownej kalibracji. To ograniczenie sprzętowe sondy przy wyższym napięciu.
>
> **Zalecane rozwiązanie**: dodaj [przetwornicę obniżającą DC-DC LM2596](https://www.amazon.fr/dp/B0FLYNNNW) (~2€) między szyną akumulatora a samym odpieniaczem, ustawioną na 24,0V na wyjściu.
>
> <p align="center">
>   <img src="docs/images/lm2596.png" alt="LM2596 DC-DC buck converter" width="200">
> </p>
>
> Podłącz ją do złącza IP68 odpieniacza (tylko piny 1+3). Następnie skalibruj ponownie czujnik kubka w aplikacji ReefBeat, w integracji [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) albo w [ha-reef-card](https://github.com/Elwinmage/ha-reef-card). ReefWave i ReefRun pozostają podłączone bezpośrednio do akumulatora — przy 26-27V działają bez zarzutu.

#### ✅ Co zyskujesz

- Ciągłość zasilania podczas zaników (czas pracy ~6-12 h zależnie od pomp)
- Żadna interwencja nie jest potrzebna, gdy zabraknie prądu
- Bez monitorowania i bez ograniczania: pompy pracują na 100 %, aż akumulator się wyczerpie

#### ❌ Ograniczenia

- Brak wglądu w stan akumulatora
- Brak ograniczania: akumulator szybko się wyczerpuje i wszystko wyłącza się naraz
- Ryzyko powtarzających się głębokich rozładowań → przyspieszone starzenie

---

### Poziom 2 — Zestaw normalny *(zalecany)*


<p align="center">
  <img src="docs/images/level2.png" alt="level2">
</p>

> **Cel**: dodać monitorowanie akumulatora w czasie rzeczywistym, automatyczne wykrywanie zaników i stopniowe ograniczanie pomp zależnie od SoC. To poziom **zalecany** dla stałej instalacji.

#### 📦 Dodatkowy sprzęt (ponad poziom 1)

| Element | Sugerowany model | Cena orientacyjna |
|---|---|---|
| ![INA226](docs/images/ina226.png) **Moduł INA226 0-36V/20A** (bocznik 2 mΩ na płytce) | [Fasizi INA226 20A](https://www.amazon.fr/dp/B0B7MYYT2V) | ~14 € |
| ![Pi](docs/images/rpi.png) **Raspberry Pi 3 B+** (lub nowszy) | [Pi 3 B+ 1GB w Kubii](https://www.kubii.com/fr/cartes-nano-ordinateurs/2119-raspberry-pi-3-modele-b-1-gb-kubii-5056561800318.html) | ~40 € |
| microSD 16 GB klasy 10 + zasilacz USB do Pi | — | ~15 € |
| Przetwornica DC-DC 24V → 5V 3A do Pi | Regulator obniżający (buck) | ~8 € |
| ![Finder](docs/images/finder.png) **Przekaźnik Finder 40.61.8.230.4000** (cewka 230V, 1 NO/NC) | [Finder 40.61](https://www.amazon.fr/dp/B003A611AE) | ~12 € |
| ![Support](docs/images/support.png) **Gniazdo DIN Finder 95.95.3** | [Finder 95.95.3](https://www.amazon.fr/dp/B0018L99AC) | ~8 € |
| Szyna DIN 35 mm (10 cm) + mała skrzynka elektryczna | — | ~15 € |

**Dodatkowy budżet: ~112 €** — **Łączny budżet poziomu 2: ~402 €**

#### 🔌 Schemat połączeń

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

#### 📝 Szczegóły okablowania

**Podłączenie bocznika INA226** (najważniejsze):

Moduł INA226 musi być włączony **szeregowo na biegunie + akumulatora**, między akumulatorem a wszystkimi odbiornikami. Tylko tak może mierzyć prąd netto wpływający i wypływający.

```
Battery (+) ──► [IN+ shunt INA226 IN−] ──► Bus + 24V ─┬─► Charger (output)
                                                        ├─► DC-DC to Pi
                                                        ├─► ReefRun
                                                        ├─► ReefWave
                                                        └─► DC Skimmer

Battery (−) ──────────────────────────► Bus − (common)
```

Bocznik widzi:
- **prąd dodatni** = akumulator się rozładowuje (zasila odbiorniki)
- **prąd ujemny** = akumulator się ładuje (z ładowarki)

**Podłączenie przekaźnika wykrywania zaniku**:

Finder 40.61.8.230 to **detektor braku napięcia sieci**: jego cewka jest zasilana napięciem 230V, a styki NO/NC przełączają się, gdy sieć zanika.

| Zacisk gniazda 95.95.3 | Połączenie |
|---|---|
| A1 | Faza 230V |
| A2 | Neutralny 230V |
| 11 (wspólny) | GND Pi (Pin 39) |
| 12 (NC) | Pin 37 Pi (GPIO 26, z wewnętrznym pull-upem) |

Sieć obecna → cewka wzbudzona → styk NC otwarty → GPIO odczytuje 1 (podciągnięte do 3,3V).
Zanik → cewka puszcza → styk NC się zamyka → GPIO ściągnięte do GND, odczytuje 0.

**Połączenia Pi → INA226** (4 przewody):

| GPIO Pi | INA226 |
|---|---|
| Pin 1 (3.3V) | VCC |
| Pin 6 (GND) | GND |
| Pin 3 (GPIO 2 SDA) | SDA |
| Pin 5 (GPIO 3 SCL) | SCL |

#### ✅ Co zyskujesz

- **Monitorowanie w czasie rzeczywistym**: napięcie, prąd i moc akumulatora, SoC metodą zliczania kulombów
- **Wykrycie zaniku w < 1 sekundę** dzięki przekaźnikowi
- **Automatyczne ograniczanie**: ReefWave schodzą do 70 %, potem 50 %, potem 10 % wraz ze spadkiem SoC; odpieniacz wyłącza się w trybie przetrwania; itd.
- **Migawki konfiguracji**: w chwili zaniku pierwotna konfiguracja pomp jest zapisywana na dysku; po powrocie zasilania zostaje przywrócona bez zmian
- **Bufor MQTT**: gdy HA jest niedostępny (przy prawdziwym zaniku niemal zawsze), pomiary są zapisywane lokalnie i wysyłane ponownie, gdy broker wróci → dostajesz **pełną krzywą rozładowania** w HA
- **Failover sieci**: jeśli padnie także router Wi-Fi, Pi przełącza się w tryb hotspotu, aby pozostać osiągalny

---

### Poziom 3 — Zestaw zaawansowany

<p align="center">
  <img src="docs/images/level3.png" alt="level3">
</p>

> **Cel**: dodać zdalne monitorowanie ładowarki, podłączony do sieci wyłącznik nadprądowy do **zaplanowanych testów rozładowania** oraz zapasowe 4G LTE dla powiadomień, gdy wszystkie sieci leżą.
>
> Trzy dodatki tego poziomu są **niezależne** — możesz zainstalować dowolną ich kombinację:

| Dodatek | Przeznaczenie | Można zainstalować osobno? |
|---|---|---|
| 🔌 **Ładowarka Victron BLE** | Cicha ładowarka + stan ładowarki w HA | ✅ Tak |
| ⚡ **Wyłącznik sterowany z sieci** | Zautomatyzowane testy rozładowania z HA | ✅ Tak |
| 📶 **Moduł 4G LTE** | Powiadomienia + dostęp do chmury ReefBeat, gdy Wi-Fi nie działa | ✅ Tak |

#### 📦 Dodatkowy sprzęt (ponad poziom 2)

| Element | Sugerowany model | Cena orientacyjna |
|---|---|---|
| ![Charger BLE](docs/images/chargeur.png) **Victron Blue Smart IP22 24/12** *(zastępuje ładowarkę Kepworth — cicha + BLE)* | [Victron Blue Smart IP22 24/12](https://www.amazon.fr/dp/B08P4Z8NL6) | ~155 € |
| ![Circuit breaker](docs/images/disjoncteur.png) **Wyłącznik nadprądowy Wi-Fi 16A z licznikiem** | [Tongou TO-Q-SY1-JWT](https://www.amazon.fr/dp/B08ND2RGX8) | ~30 € |
| ![SIM7600G-H](docs/images/sim7600g-h.png) **HAT 4G SIM7600G-H** *(zalecany — zintegrowany z Pi, RNDIS)* | [Kubii SIM7600G-H HAT](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) | ~75 € |
| ![DC-DC 5V](docs/images/dcdc-5v.png) **Moduł DC-DC 24V→5V 5A** *(wymagany z HAT-em SIM7600 — samo USB akumulatora nie zasili obu)* | [DC-DC Buck 9-36V to 5.2V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) | ~2.50 € |

*Albo, jako alternatywa dla SIM7600:*

| Element | Sugerowany model | Cena orientacyjna |
|---|---|---|
| ![Huawei E3372h](docs/images/huawei-e3372h-320.png) **Modem USB 4G Huawei E3372h-320** *(plug and play, bez dodatkowego zasilania)* | [Huawei E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) | ~40 € |
| **Tethering USB ze smartfona** *(bez dodatkowego sprzętu, telefon zasilany z USB RPi)* | — | 0 € |

**Maksymalny dodatkowy budżet: ~262 €** (wszystkie trzy z SIM7600) — **Łączny budżet poziomu 3: ~664 €**

#### 🔌 Schemat połączeń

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

#### 📝 Szczegóły

**Wyłącznik Tongou TO-Q-SY1-JWT**:

Modułowy wyłącznik na szynę DIN sterowany przez Wi-Fi (protokół Tuya, do zintegrowania z HA przez [Local Tuya](https://github.com/rospogrigio/localtuya) lub oficjalną integrację Tuya Cloud). Udostępnia też pomiary kWh / V / A w czasie rzeczywistym — przydatne, by sprawdzić, że przy symulowanym zaniku układ przechodzi na akumulator.

**Okablowanie**: wyłącznik montuje się **bezpośrednio przed** ładowarką Victron i przekaźnikiem Finder. Gdy wyłączysz go z HA, jest to dokładnie to samo co prawdziwy zanik zasilania:

- Ładowarka przestaje dostarczać energię
- Przekaźnik Finder widzi brak napięcia → styk się przełącza
- Pi widzi zanik przez GPIO i natychmiast uruchamia ograniczanie

**Ładowarka Victron Blue Smart IP22 24/12 (z BLE)**:

Zastępuje ładowarkę Kepworth dostarczaną z akumulatorem. Oprócz Bluetooth Low Energy **jest wyraźnie cichsza**: chłodzenie pasywne przy małym ładowaniu, wentylator włącza się dopiero przy pełnym ładowaniu powyżej 8A. Idealna, jeśli system stoi w części mieszkalnej.

Publikuje w HA:
- Stan ładowarki (`storage` / `bulk` / `absorption` / `float`)
- Napięcie i prąd wyjściowy w czasie rzeczywistym
- Kody błędów (przegrzanie, napięcie akumulatora poza zakresem…)

Konfiguracja: pobierz **klucz szyfrowania** z aplikacji VictronConnect (Settings → Product Info → Instant Readout → „Show”) i wpisz go w kreatorze konfiguracji.

**HAT 4G SIM7600G-H** *(zalecany)*:

<p align="center">
  <img src="docs/images/sim7600g-h.png" alt="SIM7600G-H 4G HAT" width="300">
</p>

[HAT SIM7600G-H](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) (~75€) łączy się z Raspberry Pi przez USB. LTE Cat4 150 Mb/s, pasma globalne, z pozycjonowaniem GNSS.

Kreator konfiguruje go automatycznie w **trybie RNDIS** — moduł pojawia się jako interfejs sieciowy USB (`usb0`) z DHCP. Po pierwszej konfiguracji do transmisji danych nie potrzeba PPP, QMI ani poleceń AT.

**Pierwsza konfiguracja** (wykonuje ją kreator):
1. Ustawienie APN: `AT+CGDCONT=1,"IP","your_apn"`
2. Przełączenie na RNDIS: `AT+CUSBPIDSWITCH=9011,1,1`
3. Moduł uruchamia się ponownie → pojawia się `usb0` z adresem IP z DHCP

Po pierwszej konfiguracji moduł przy każdym starcie RPi uruchamia się automatycznie w trybie RNDIS — w pełni samodzielnie.

> ⚡ **Uwaga o zasilaniu**: wbudowany port USB akumulatora może zasilić samo Pi (~2,1A), ale **nie Pi i HAT SIM7600 jednocześnie**. Używając SIM7600, zasilaj RPi przez USB z [modułu obniżającego DC-DC 24V→5V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) (~2.50€) podłączonego do szyny +24V akumulatora.

**Test:** `python3 test_sim7600.py` wykonuje pełną diagnostykę (port szeregowy, SIM, sygnał, sieć, łączność).

**Monitorowanie LTE**: co 10 minut (konfigurowalne) system odpytuje modem poleceniami AT i publikuje w HA: siłę sygnału (dBm), jakość sygnału, operatora, typ sieci (4G/3G/2G), stan SIM, model modemu, firmware, IMEI, IP i stan łączności.

##### Alternatywa: Huawei E3372h-320

<p align="center">
  <img src="docs/images/huawei-e3372h-320.png" alt="Huawei E3372h-320" width="300">
</p>

[E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) (~40€) to prostsze rozwiązanie plug and play. Wystarczy wpiąć go do portu USB Pi z aktywną kartą SIM — tworzy wirtualny interfejs Ethernet (`eth1`), bez żadnej konfiguracji. Interfejs WWW HiLink pod adresem `http://192.168.8.1`.

> 🔑 **PIN karty SIM**: podczas konfiguracji kreator wykrywa, czy SIM wymaga PIN-u, wpisuje go i proponuje **wyłączenie go na stałe**. Zdecydowanie zalecane — w przeciwnym razie modem nie połączy się ponownie po cyklu zasilania.

##### Alternatywa: tethering USB

Jeśli nie chcesz kupować modemu, możesz użyć **smartfona podłączonego przez USB** jako modemu 4G/5G. Włącz tethering USB w telefonie (Ustawienia → Sieć → Hotspot → Tethering USB), podłącz go do RPi, a kreator go wykryje. Telefon jest zasilany przez USB z RPi (pracującego na akumulatorze), więc pozostaje naładowany podczas zaniku.

**Brama internetowa 4G dla urządzeń ReefBeat** *(wszystkie trzy opcje LTE)*: gdy hotspot RPi jest aktywny, RPi działa jako router NAT — przekazuje przez 4G ruch internetowy urządzeń ReefBeat (połączonych z hotspotem). **Aplikacja mobilna Red Sea nadal działa** podczas zaniku zasilania.

#### ✅ Co zyskujesz

- **Zdalne sterowanie zasilaniem sieciowym** akumulatora, z HA
- **Zaplanowane testy rozładowania**: zobacz [sekcję o blueprincie](#-blueprint-automatycznego-testu-akumulatora)
- **Pełny wgląd w ładowarkę** (tryb, prąd, błędy)
- **Pomiar całkowitego zużycia** w kWh przez wyłącznik Tongou
- **Powiadomienia nawet wtedy, gdy wszystko leży**, dzięki 4G LTE
- **Aplikacja mobilna Red Sea nadal działa** podczas zaników (brama 4G)
- **Telemetria LTE w HA** — sygnał, operator, typ sieci, stan SIM, IMEI

---

### Wydłużanie czasu pracy

<p align="center">
  <img src="docs/images/level3_upgraded.png" alt="level3_upgraded">
</p>

> **Cel**: podwoić (lub bardziej zwiększyć) pojemność akumulatora na dłuższe zaniki.

Najprostsza i najbezpieczniejsza metoda to dodanie jednego lub kilku **identycznych akumulatorów równolegle**. Akumulatory LiFePO₄ z wewnętrznym BMS (jak Kepworth 24V 60Ah) natywnie obsługują pracę równoległą.

#### 📦 Sprzęt na każdy dodatkowy akumulator

| Element | Cena orientacyjna |
|---|---|
| 1× identyczny akumulator LiFePO₄ 24V 60Ah | ~260 € |
| 2× przewody łączące 2,5 mm² (50 cm czerwony + 50 cm czarny, zaciśnięte) | ~10 € |
| 1× **bezpiecznik 15A** w linii (jeden na każdy dodatkowy akumulator) | ~3 € |

**Budżet na każde +60 Ah: ~273 €**

#### 🔌 Schemat połączenia równoległego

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

#### 📝 Ważne zasady

1. **Tylko identyczne akumulatory**: ta sama marka, ten sam model, najlepiej ten sam wiek. Mieszanie akumulatorów o różnej pojemności lub w różnym wieku przeciąża najsłabszy → przyspieszone starzenie.
2. **Wstępne wyrównanie**: przed połączeniem równoległym naładuj każdy akumulator osobno do 100 % i sprawdź, czy mają to samo napięcie (±0,1V). W przeciwnym razie wyrównanie nastąpi dużym prądem między akumulatorami → ryzyko stopienia końcówek.
3. **Przewody o tym samym przekroju**: jeśli jeden akumulator ma dłuższy lub cieńszy przewód, będzie się rozładowywał słabiej → trwała nierównowaga.
4. **Jeden bezpiecznik na akumulator**, a nie jeden wspólny: gdy jeden akumulator zawiedzie, odłączony zostanie tylko on.
5. **Bez zmian przy boczniku INA226**: pozostaje na wspólnej szynie i widzi **łączny** prąd obu akumulatorów — dokładnie to, czego potrzeba do SoC.

#### 📊 Łączne pojemności i szacowane czasy pracy

Dla typowego zestawu (2× ReefWave 45 + 1× ReefRun 12000 + DC Skimmer + Pi):

| Konfiguracja | Pojemność użytkowa | Docelowy czas pracy 24 h |
|---|---|---|
| 1× 60 Ah | 1228 Wh | osiągalny (szacunkowo 32 h) |
| 2× 60 Ah | 2457 Wh | z zapasem (szacunkowo ponad 60 h) |
| 3× 60 Ah | 3686 Wh | z dużym nadmiarem (ponad 90 h) |

> ⚠️ Po dodaniu akumulatora uruchom ponownie kreator `configure.py`, aby zaktualizować łączną pojemność w `config.json`. Obliczanie scenariuszy uwzględni ją automatycznie.

---

## ⚙️ Konfiguracja

Kreator `configure.py` jest interaktywny i dwujęzyczny (FR/EN zależnie od ustawień regionalnych). Prowadzi przez kilka kroków:

1. **Sieć** — potwierdzenie SSID Wi-Fi (odczytanego z NetworkManagera)
2. **Wykrywanie urządzeń ReefBeat** — automatyczne skanowanie podsieci, wybór urządzeń do podtrzymania
3. **Wykrywanie zaniku** — GPIO przekaźnika (zalecane) lub monitorowanie prądu
4. **Akumulator** — pojemność pakietu (Ah)
5. **Monitorowanie** — INA226 (obowiązkowy, wykrywany automatycznie na I2C) + Victron BLE (opcjonalnie)
6. **Tryb podtrzymania** — do wyboru:
   - **Auto** (zalecany): ustawiasz docelowy czas pracy, kreator rozpoznaje Pi, pyta o odbiorniki pomocnicze i wylicza optymalne poziomy SoC oraz intensywności
   - **Prosty**: jedna prędkość podtrzymania dla wszystkiego
7. **MQTT** — parametry połączenia z Home Assistant
8. **Powiadomienia push** — temat ntfy.sh + zapasowe 4G LTE (E3372h lub tethering) + brama NAT
   Potem opcjonalny **nadzór trybu Poseidon**
9. **Zaplanowany restart** — automatyczny restart RPi przez cron (pomijany przy pracy na akumulatorze)
10. **Interwał odpytywania**

Wynik jest zapisywany w `config.json` i w razie potrzeby można go edytować ręcznie.

---

## 🏠 Home Assistant

### Czujniki publikowane automatycznie

Wszystkie czujniki pojawiają się w HA automatycznie, gdy tylko zostaną opublikowane konfiguracje wykrywania MQTT.

| Czujnik | Opis |
|---|---|
| `sensor.reef_battery_voltage` | Napięcie akumulatora (V) |
| `sensor.reef_battery_current` | Prąd (A, + = rozładowanie) |
| `sensor.reef_battery_power` | Moc (W) |
| `sensor.reef_battery_soc` | Stan naładowania (%) |
| `sensor.reef_battery_power_state` | mains / battery |
| `sensor.reef_battery_pump_intensity` | Średnia intensywność pomp (%) |
| `sensor.reef_battery_runtime` | Szacowany czas pracy (h) — zawsze pokazuje „gdyby prąd zniknął teraz” |
| `sensor.reef_battery_outage_duration` | Czas trwania bieżącego zaniku (min) |
| `sensor.reef_battery_network_mode` | client / rejoin / hotspot |
| `sensor.reef_battery_monitor_source` | ina226 |

**Jeśli skonfigurowano Victron BLE** (poziom 3):

| Czujnik | Opis |
|---|---|
| `sensor.reef_battery_charger_voltage` | Napięcie wyjściowe ładowarki (V) |
| `sensor.reef_battery_charger_current` | Prąd wyjściowy ładowarki (A) |
| `sensor.reef_battery_charger_state` | bulk / absorption / float / storage |
| `sensor.reef_battery_charger_error` | no_error / … |
| `sensor.reef_battery_charger_power` | Moc wyjściowa ładowarki (W) |

**Stabilne znaczniki.** Każdy z powyższych czujników pomiarowych ma atrybut `reef_role` (`battery_power`, `battery_soc`, `power_state`, `runtime`, `charger_power`…): [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) i blueprint testu akumulatora znajdują encje właśnie po nim, więc zmiana nazwy encji w Home Assistant niczego nie psuje. Czujnik intensywności pomp ma też atrybut `controllers` z listą pomp sterowanych przez tę usługę (nazwa urządzenia, identyfikator sprzętowy i kanał pompy ReefRun): karta pokazuje te pompy w widoku przepływu energii i podąża za listą po ponownym uruchomieniu `configure.py` i restarcie usługi.

**Jeśli skonfigurowano 4G LTE** (poziom 3):

| Czujnik | Opis |
|---|---|
| `sensor.reef_battery_lte_signal` | Siła sygnału (dBm) |
| `sensor.reef_battery_lte_signal_quality` | Jakość sygnału (skala RSSI 0-31) |
| `sensor.reef_battery_lte_operator` | Nazwa operatora (np. Orange F) |
| `sensor.reef_battery_lte_network_type` | Typ sieci (LTE/HSPA+/EDGE/GSM) |
| `sensor.reef_battery_lte_sim_status` | Stan SIM (ready/pin_required/absent) |
| `sensor.reef_battery_lte_connected` | Internet osiągalny przez 4G (ON/OFF) |
| `sensor.reef_battery_lte_ip` | Adres IP interfejsu LTE |
| `sensor.reef_battery_lte_model` | Model modemu |
| `sensor.reef_battery_lte_manufacturer` | Producent modemu |
| `sensor.reef_battery_lte_firmware` | Wersja firmware'u modemu |
| `sensor.reef_battery_lte_imei` | IMEI modemu |

Czujniki LTE są aktualizowane co 10 minut (konfigurowalne przez `lte_monitor.check_interval_min` w `config.json`).

### Bufor MQTT

Podczas zaniku HA i broker MQTT są prawie zawsze niedostępne (zależą od tego samego zasilania sieciowego). Usługa zapisuje wszystkie pomiary do `/var/lib/reefbeat-energy-backup/mqtt/messages.jsonl` i wysyła je ponownie automatycznie, gdy broker wróci → dostajesz pełną krzywą po fakcie, bez dziur.

Opcjonalna konfiguracja w `config.json`:

```json
"mqtt": {
  "buffer_dir": "/var/lib/reefbeat-energy-backup/mqtt",
  "buffer_retention_days": 7
}
```

---

## 🔀 Failover sieci — pełny przebieg

Gdy zostanie wykryty zanik zasilania i padnie domowy router, pełna sekwencja wygląda tak:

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

## 📱 Powiadomienia push (ntfy.sh)

Odbieraj alerty bezpośrednio na telefonie, bez Home Assistant, dzięki bezpłatnej usłudze [ntfy.sh](https://ntfy.sh).

**Uruchomienie:**
1. Zainstaluj aplikację ntfy ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [iOS](https://apps.apple.com/app/ntfy/id1625396347))
2. Zasubskrybuj swój temat (ustawiony w kreatorze)
3. To wszystko — powiadomienia są wysyłane automatycznie, gdy zabraknie zasilania

**Zgłaszane zdarzenia** (tylko podczas zaników):
- ⚡ Wykryto zanik zasilania (z SoC i szacowanym czasem pracy)
- ✅ Zasilanie przywrócone (z czasem trwania zaniku)
- 🟡🟠🔴 Zmiany poziomu pomp (eco → przetrwanie → krytyczny)
- 🚨 Akumulator krytycznie rozładowany (alerty powtarzane co 60 s)
- 📡 Stan failoveru sieci

**Priorytety:** zanik = `high` (dźwięk), krytyczny = `urgent` (uporczywy alarm), informacja = `default` (cicho)

**Test z wiersza poleceń:**

```bash
python3 test_notif.py                     # Simple test
python3 test_notif.py --type outage       # Simulate power outage
python3 test_notif.py --type critical     # Simulate critical battery (alarm)
python3 test_notif.py --type restored     # Simulate power restored
python3 test_notif.py --lte              # Force send via 4G modem
python3 test_notif.py --message "Hello"   # Custom message
```

---

## 🔱 Nadzór trybu Poseidon

[Tryb Poseidon](https://github.com/Elwinmage/ha-reefbeat-component/blob/main/doc/pl/poseidon.pl.md#tryb-poseidon) kieruje Twoje urządzenia ReefBeat na przekaźnik MQTT wewnątrz Home Assistant. Jeśli ten przekaźnik zawiedzie, urządzenia tracą chmurę Red Sea. Ta usługa obserwuje przekaźnik z zewnątrz i przełącza urządzenia z powrotem na broker Red Sea.

| Sytuacja | Co robi |
|---|---|
| Przekaźnik odpowiada i co najmniej jedno urządzenie wymienia dane z Red Sea | Nic: utrzymuje aktualną listę urządzeń i ich kluczy |
| Nic nie jest w trybie Poseidon | Nic |
| Brak odpowiedzi albo całkowity brak ruchu | Powiadamia, potem sprawdza ponownie po `retry_delay_min` |
| Nadal błąd, broker Red Sea osiągalny | **Wszystkie** urządzenia wracają do trybu normalnego, potem powiadomienie, które je wymienia |
| Nadal błąd, broker Red Sea nieosiągalny | Nic, urządzenia pozostają nietknięte: nie ma Internetu |
| Za chwilę startuje hotspot | Najpierw wszystkie urządzenia wracają do trybu normalnego, bez żadnego sprawdzania: na hotspocie nie dosięgną przekaźnika. Sprawdzanie jest wstrzymane, dopóki hotspot się nie zatrzyma |

Urządzenie w trybie konserwacji nigdy nie przełącza pozostałych: wystarczy, że jedno urządzenie się odzywa. W najgorszym razie urządzenia wracają około 20 minut po awarii, co zostawia czas na restart Home Assistant. Nadzór nigdy nie włącza trybu Poseidon: robisz to ponownie sam z Home Assistant, gdy wszystko zostanie naprawione.

### Uruchomienie

`python3 configure.py` o to pyta, możesz też edytować `config.json`:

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

`port` i `key` pochodzą z *Poseidon > Konfiguruj > Ustawienia Poseidon* w Home Assistant. Przetestuj je poleceniem:

```bash
python3 poseidon_watchdog.py --config config.json status
```

Następnie uruchom usługę ponownie. Pamięć podręczna zawiera klucze Twoich urządzeń, więc jest zapisywana jako czytelna tylko dla właściciela. `config.json` zawiera klucz nadzoru: zachowaj go dla siebie.

> [!NOTE]
> Instalacja zaktualizowana z wcześniejszej wersji wymaga pakietu `cryptography`: `pip3 install --break-system-packages cryptography`. Bez niego nadzór pozostaje wyłączony, a log to zgłasza.

> [!NOTE]
> Do hotspotu mogą dołączyć tylko urządzenia objęte podtrzymaniem (biała lista MAC). Urządzenie w trybie Poseidon, które jest nieosiągalne przed jego startem i nie ma go na Twojej liście podtrzymania, zostaje na przekaźniku do powrotu sieci domowej; powiadomienie podaje jego nazwę.

Aby nadzorować przekaźnik bez sprzętu do podtrzymania zasilania, uruchom sam moduł na dowolnej maszynie z Pythonem i `cryptography`: `python3 poseidon_watchdog.py --config config.json run`.

---

## 🤖 Blueprint automatycznego testu akumulatora

> **Dostępny tylko z poziomem 3** (wymaga wyłącznika Tongou).

Ten blueprint Home Assistant okresowo uruchamia **prawdziwy test rozładowania**: wyłącza wyłącznik sieciowy na 40 minut, obserwuje krzywą rozładowania i porównuje ją z prognozą wyliczoną przez scenariusz.

### Jak to działa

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

### Instalacja blueprintu

1. W Home Assistant przejdź do **Ustawienia → Automatyzacje oraz sceny → Schematy**
2. Kliknij **Importuj schemat** (w prawym dolnym rogu)
3. Wklej ten adres URL:
   ```
   https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/refs/heads/main/blueprints/reef_battery_test.yaml
   ```
4. Kliknij **Podgląd**, a potem **Importuj schemat**
5. Przejdź do **Automatyzacje → Utwórz automatyzację → Utwórz ze schematu**
6. Wybierz **reefbeat⚡Backup — Battery Test**
7. Uzupełnij: harmonogram, osobę, usługę powiadomień, przełącznik wyłącznika, czujniki SoC/napięcia/mocy, pojemność akumulatora, czas testu, tolerancję, awaryjny próg napięcia

### Ważne środki ostrożności

⚠️ **Nigdy nie uruchamiaj testu, gdy nikogo nie ma w domu**: jeśli akumulator jest w złym stanie albo scenariusz jest źle skalibrowany, test może doprowadzić do całkowitego zatrzymania pomp po upływie 40 minut. Ktoś musi móc zainterweniować ręcznie.

⚠️ **Pierwsze użycie**: najpierw wykonaj test **ręczny** (wyłącz wyłącznik ręcznie na 5-10 min), aby sprawdzić, że cały system reaguje poprawnie, zanim zaplanujesz automatyczne testy 40-minutowe.

⚠️ **Pora**: unikaj godzin karmienia ryb i koralowców. Wybierz spokojny przedział czasu.

---

## 📁 Struktura projektu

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

## 🔧 Narzędzia wiersza poleceń

| Polecenie | Opis |
|-----------|------|
| `python3 configure.py` | Ponowna konfiguracja (ponowne uruchomienie kreatora) |
| `python3 test_reefbeat.py` | Test komunikacji z urządzeniami ReefBeat |
| `python3 test_reefbeat.py --read` | Odczyt bieżącego stanu wszystkich urządzeń |
| `python3 test_reefbeat.py --test-all` | Pełny cykl testowy (odczyt → zmiana → weryfikacja → przywrócenie) |
| `python3 test_sim7600.py` | Test modułu 4G SIM7600G-H (port szeregowy, SIM, sygnał, łączność) |
| `python3 test_notif.py` | Test powiadomień push |
| `python3 update.py` | Sprawdzenie aktualizacji |
| `python3 update.py --install` | Instalacja dostępnej aktualizacji |
| `python3 ble_scan.py` | Wyszukiwanie urządzeń Victron BLE |
| `python3 setup.py --check` | Sprawdzenie zależności i sprzętu |

---

## ⏰ Zaplanowany restart

Kreator może ustawić automatyczny restart RPi przez cron, aby zapobiegać długoterminowym problemom ze stabilnością (wycieki pamięci, procesy zombie). Restart jest **automatycznie pomijany, jeśli system pracuje na akumulatorze** — przed restartem sprawdzany jest GPIO przekaźnika.

Przykładowa konfiguracja (przez kreator):
- Interwał: codziennie (konfigurowalny od 1 do 30 dni)
- Godzina: 01:00 (dowolne HH:MM)
- Zadanie cron: `/etc/cron.d/reefbeat-reboot`
- Skrypt sprawdzający: `/usr/local/bin/reefbeat-reboot-check.sh`

Aby wyłączyć go ręcznie:

```bash
sudo rm /etc/cron.d/reefbeat-reboot
```

---

## 🔄 Aktualizacje

### Z Home Assistant

Encja `update` pojawia się w HA automatycznie (`update.reef_battery_update`). Pokazuje wersję bieżącą i najnowszą, z przyciskiem **Zainstaluj**, gdy dostępna jest aktualizacja — tak jak każdy dodatek HA.

Usługa sprawdza GitHuba co 6 godzin (konfigurowalne). Po kliknięciu „Zainstaluj” aktualizacja zostaje pobrana, powstaje kopia zapasowa config.json, a usługa uruchamia się ponownie automatycznie.

### Z wiersza poleceń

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

## 🔌 Power Flow Card Plus (opcjonalny dashboard)

> [!TIP]
> [ha-reef-card](https://github.com/Elwinmage/ha-reef-card/blob/main/doc/pl/energybackup.pl.md#zasilanie-awaryjne) rysuje ten widok sama: bez YAML-a i bez czujnika szablonowego. Poniższa ręczna konfiguracja przydaje się tylko do własnego dashboardu.

<p align="center">
  <img src="docs/images/power-flow-card.png" alt="Powerflow Card center">
</p>

Przepływy energii systemu akumulatorowego możesz pokazać na dashboardzie Home Assistant za pomocą [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) (*Ustawienia > Marketplace*).

Karta pokazuje w czasie rzeczywistym przepływy energii między siecią (mains), akumulatorem i każdą pompą (pompy falujące ReefWave, pompa obiegowa ReefRun, DC Skimmer), z dynamicznymi ikonami zmieniającymi się zależnie od stanu pompy.

> 💡 **Z [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) niczego z poniższych rzeczy nie trzeba pisać ręcznie.** Wybierz w karcie urządzenie `Reef Battery Backup`: karta znajduje czujniki usługi i Twoje pompy oraz sama konfiguruje Power Flow Card Plus (Power Flow Card Plus musi być mimo to zainstalowana; karta podaje do niej odnośnik, gdy jej brakuje). Poniższa ręczna konfiguracja jest przeznaczona dla dashboardu bez ha-reef-card.

#### Czujniki szablonowe dla węzłów pomp

Dodaj te czujniki szablonowe do swojego `configuration.yaml`, aby zagregować prędkości pomp dla Power Flow Card. Dostosuj identyfikatory encji do swoich urządzeń:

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

#### Dynamiczne ikony przez `config-template-card`

`power-flow-card-plus` obsługuje tylko statyczną ikonę dla każdego węzła `individual` ([dyskusja nr 355](https://github.com/flixlix/power-flow-card-plus/discussions/355)). Aby przełączać ikony zależnie od stanu pompy (`redsea:gyre-off/min/med/max`, `redsea:pump-on/off`, `redsea:skimmer-on/off`), opakuj kartę w [`config-template-card`](https://github.com/iantrich/config-template-card) (*Ustawienia > Marketplace*): opakowanie ponownie wylicza zmienne `${...}` za każdym razem, gdy wymieniona encja zmienia stan, i przekazuje ostateczną konfigurację do karty wewnętrznej.

Pełny działający przykład (dostosuj identyfikatory encji do swoich urządzeń):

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

Uwagi do wartości:

- **Akumulator**: `sensor.reef_battery_backup_puissance` jest dodatni, gdy akumulator się rozładowuje — tego właśnie Power Flow Card Plus oczekuje od pojedynczej encji akumulatora. **Nie** ustawiaj `invert_state: true`: ładowanie i rozładowanie zostałyby zamienione, a węzeł akwarium pozostawałby na 0 W podczas zaniku.
- **Sieć**: encja `grid` musi być mocą w W. `sensor.reef_battery_backup_puissance_chargeur` istnieje tylko z ładowarką Victron (poziom 3); bez niej pomiń blok `grid`. Ładowarka zasila zarówno akumulator, jak i pompy, więc karta pokazuje na węźle akwarium `moc ładowarki − ładowanie akumulatora`.
- **Topologia** (Power Flow Card Plus 0.5.0 i nowsze): `topology: battery_hub` odpowiada okablowaniu tego podtrzymania, w którym akumulator siedzi na szynie między ładowarką a pompami (UPS prądu stałego: każdy odbiornik przechodzi przez akumulator). Karta rysuje wtedy sieć → akumulator → akwarium i nigdy przewodu sieć → akwarium omijającego akumulator. Starsze wersje ignorują tę opcję i rysują układ `standard`. Nie używaj `isolated_battery`: usuwa przewód sieć ↔ akumulator, czyli właśnie ten, z którego korzysta ładowarka.
- **Akwarium**: wartość węzła `home` wylicza karta. Jego `entity` (licznik zużytej energii) to tylko to, co otwiera kliknięcie w węzeł.
- **Pompy ReefRun**: encje `number` prędkości są używane bezpośrednio; nie potrzeba dla nich czujnika szablonowego.

> 💡 Ikony `redsea:gyre-*`, `redsea:pump-*` i `redsea:skimmer-*` pochodzą z niestandardowego pakietu ikon [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component).

---

## ⚠️ Ważne: ReefWave i synchronizacja z chmurą

> **Urządzenia ReefWave są „podległe chmurze”** — to jedyne urządzenia ReefBeat sterowane przez chmurę Red Sea, a nie lokalnie.

Gdy reefbeat⚡Backup zmienia program fal ReefWave podczas zaniku (zmniejszenie intensywności, przejście na przepływ jednostajny), korzysta z **lokalnego API HTTP**, które działa bez zarzutu — urządzenie natychmiast zmienia zachowanie.

Jednak **chmura Red Sea i aplikacja mobilna nie wiedzą o tej zmianie**. Chmura nadal uważa, że ReefWave wykonuje swój pierwotny harmonogram. Oznacza to:

**Podczas zaniku:**
- ✅ ReefWave fizycznie pracuje ze zmniejszoną intensywnością (lokalne API działa)
- ✅ Home Assistant widzi poprawny stan (czyta bezpośrednio z urządzenia)
- ⚠️ Aplikacja mobilna ReefBeat pokazuje stary harmonogram (czyta z chmury)

**Gdy wraca zasilanie:**
- ✅ reefbeat⚡Backup przywraca pierwotny program fal ze swojej migawki
- ✅ Urządzenie, Home Assistant i aplikacja mobilna znów są zsynchronizowane
- ✅ Żadna ręczna interwencja nie jest potrzebna

**W praktyce** to nie problem: podczas zaniku nie zarządza się programami fal z aplikacji. Liczy się to, że pompy fizycznie pracują z właściwą intensywnością i że wszystko zostaje poprawnie przywrócone po powrocie zasilania.

> 💡 To ograniczenie dotyczy tylko ReefWave. ReefRun (pompy obiegowe, odpieniacze) są sterowane lokalnie i przez cały czas pozostają zsynchronizowane z aplikacją.

---

## 🐛 Rozwiązywanie problemów

Częste problemy:

- `Failed to add edge detection` → zainstaluj `python3-rpi-lgpio`
- INA226 odczytuje `0.000A` → sprawdź, czy bocznik jest podłączony szeregowo
- Victron `'Scanner' has no attribute 'scan'` → niezgodna wersja `victron-ble`
- Brakuje czujników z wykrywania MQTT → sprawdź dane logowania i `base_topic`
- `runtime_h` pokazuje `-1.0` → zaktualizuj do najnowszej wersji (naprawione)

---

## 📜 Licencja

MIT
