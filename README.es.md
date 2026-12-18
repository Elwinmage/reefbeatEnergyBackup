# reefbeat⚡Backup

> Parte del [**ecosistema de proyectos ReefTech**](https://elwinmage.github.io/reeftank/es.html)
>
> <a href="https://elwinmage.github.io/elwintech/es/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> ReefTech es la parte de acuario de [**ElwinTech**](https://elwinmage.github.io/elwintech/es/) — toda la casa en Home Assistant, con su vista 3D animada.
<p align="center">
  <img src="icon.png"  width="50%"/>
</p>

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

# Supported Languages: [<img src="https://flagicons.lipis.dev/flags/4x3/gb.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.md) [<img src="https://flagicons.lipis.dev/flags/4x3/fr.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.fr.md) [<img src="https://flagicons.lipis.dev/flags/4x3/de.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.de.md) [<img src="https://flagicons.lipis.dev/flags/4x3/es.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.es.md) [<img src="https://flagicons.lipis.dev/flags/4x3/it.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.it.md) [<img src="https://flagicons.lipis.dev/flags/4x3/nl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.nl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pt.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pt.md)

---
Sistema autónomo de monitorización y gestión de una batería de respaldo para acuarios de arrecife Red Sea (ReefWave, ReefRun, DC Skimmer, DC Pump).

<!-- ecosystem:start -->

## Proyectos relacionados

Los proyectos ReefTech encajan entre sí: las integraciones traen tu equipo a Home Assistant, la tarjeta lo muestra y lo controla, y el respaldo lo mantiene en marcha durante un corte. Cada uno funciona también por su cuenta.

<p align="center"><a href="https://elwinmage.github.io/reeftank/"><img src="https://raw.githubusercontent.com/Elwinmage/reeftank/main/assets/flower/ecosystem-flower.png" width="480" alt="ReefTech project ecosystem" /></a></p>

<table>
  <tr>
    <th width="100px"></th>
    <th>Proyecto</th>
    <th>Función</th>
    <th>Funciona con</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/main/icon.png" width="64" alt="ha-reefbeat-component" /></td>
    <td>🐠<br /><a href="https://github.com/Elwinmage/ha-reefbeat-component"><b>ha-reefbeat-component</b></a></td>
    <td>Dispositivos Red Sea ReefBeat, controlados localmente sin cloud: ReefATO+, ReefControl, ReefControl-Power, ReefDose, ReefLed, ReefMat, ReefRun y ReefWave.<br />blueprint de alertas para modos anómalos, calibraciones y batería baja. <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/refs/heads/main/blueprints/automation/redsea_alerts.en.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled." /></a></td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-aquamedic-component/main/icon.png" width="64" alt="ha-aquamedic-component" /></td>
    <td>🌊<br /><a href="https://github.com/Elwinmage/ha-aquamedic-component"><b>ha-aquamedic-component</b></a></td>
    <td>Bombas Aqua Medic a través de la API cloud Gizwits: bombas de movimiento EcoDrift y SmartDrift, bombas DC Runner de retorno y de skimmer, bombas dosificadoras Reefdoser EVO 1, EVO 3 y EVO 5.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-vson-component/main/icon.png" width="64" alt="ha-vson-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-vson-component"><b>ha-vson-component</b></a></td>
    <td>Comederos automáticos VSON a través de la API cloud VSON: el comedero WP8621 (alimentar, batería, aviso de poca comida) y detección genérica de cualquier otro dispositivo VSON. El WP8621 también puede funcionar totalmente local con ESPHome.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-maintenance-component/main/icon.png" width="64" alt="ha-reef-maintenance-component" /></td>
    <td>🐙<br /><a href="https://github.com/Elwinmage/ha-reef-maintenance-component"><b>ha-reef-maintenance-component</b></a></td>
    <td>Seguimiento de limpieza y desgaste del equipo que Home Assistant no puede consultar: bombas de movimiento, bombas de retorno, skimmers, reactores, todo lo que mantienes a mano.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-card/main/icon.png" width="64" alt="ha-reef-card" /></td>
    <td>🪸<br /><a href="https://github.com/Elwinmage/ha-reef-card"><b>ha-reef-card</b></a></td>
    <td>Vista gráfica interactiva de cada dispositivo en tu panel, y la única forma de editar programaciones avanzadas. Lee las tres integraciones mediante el contrato <code>reef_role</code> común, sin configuración del lado de la tarjeta. También dibuja los flujos de energía de reefbeatEnergyBackup. Su tarjeta de acuario da vida a su acuario con ha-reeftank-component.</td>
    <td>las cuatro integraciones, y ha-reeftank-component para el acuario</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reeftank-component/main/icon.png" width="64" alt="ha-reeftank-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-reeftank-component"><b>ha-reeftank-component</b></a></td>
    <td>Una imagen viva de su acuario en el panel: su foto, iluminada por sus lámparas reales, con peces y corales animados, y sus dispositivos y entidades encima. Guarda los acuarios y su fauna, registra las alimentaciones.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reeftank-catalog/main/icon.png" width="64" alt="reeftank-catalog" /></td>
    <td>🐡<br /><a href="https://github.com/Elwinmage/reeftank-catalog"><b>reeftank-catalog</b></a></td>
    <td>Peces, corales y texturas de la tarjeta de acuario, descargados y mantenidos al día por ha-reeftank-component.</td>
    <td>ha-reeftank-component</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reef-colorimeter/main/icon.png" width="64" alt="reef-colorimeter" /></td>
    <td>🧪<br /><a href="https://github.com/Elwinmage/reef-colorimeter"><b>reef-colorimeter</b></a></td>
    <td>Una cámara impresa en 3D y una cámara ESP32-S3 que leen en lugar del ojo los tests colorimétricos del agua (nitrato, nitrito, yodo…), solas o desde Home Assistant. Valores registrados en ha-reeftank-component, con su tendencia y la dosis que una ReefDose o una Reefdoser EVO en dosificación asistida propone a partir de ellos, aplicada tras su sí.</td>
    <td>ha-reeftank-component, y ha-reefbeat-component o ha-aquamedic-component para la dosificación asistida</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-blueprints/main/icon.png" width="64" alt="ha-reef-blueprints" /></td>
    <td>🐬<br /><a href="https://github.com/Elwinmage/ha-reef-blueprints"><b>ha-reef-blueprints</b></a></td>
    <td>Blueprints de automatización comunes a todo el ecosistema: mantenimientos vencidos encontrados por el contrato <code>reef_role</code>, dispositivos que dejaron de responder, una prueba periódica de calentadores y una vigilancia de relés. Ocho idiomas.</td>
    <td>las cuatro integraciones</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/icon.png" width="64" alt="reefbeatEnergyBackup" /></td>
    <td>⚡<br /><b>reefbeatEnergyBackup</b><br /><i>(este repositorio)</i></td>
    <td>Respaldo por batería ante cortes de luz. Un pack 24V LiFePO₄ gobernado por una Raspberry Pi, con degradación progresiva de la velocidad de las bombas según el estado de carga.</td>
    <td>por su cuenta, o junto a ha-reefbeat-component y ha-reef-card</td>
  </tr>
</table>

Todos están documentados juntos en la [página del proyecto ReefTech](https://elwinmage.github.io/reeftank/).

<!-- ecosystem:end -->

## ⚡ Funciones

- **Monitorización de la batería** mediante INA226 (I2C, principal) + Victron BLE (auxiliar opcional para el estado del cargador)
- **Detección instantánea de cortes** mediante un relé de 230 V en un GPIO
- **Reducción progresiva de las bombas** — niveles basados en el SoC, calculados automáticamente a partir de una autonomía objetivo
- **Control por dispositivo** — cada ReefWave / ReefRun / Skimmer tiene su propia intensidad por nivel
- **Conmutación de red en 3 niveles** — Wi-Fi normal → reconexión → punto de acceso autónomo
- **Notificaciones push** — mediante [ntfy.sh](https://ntfy.sh) (gratuito, sin cuenta) + respaldo 4G LTE
- **Pasarela de internet 4G** — cuando el punto de acceso está activo, encamina el tráfico de ReefBeat por 4G para que la aplicación móvil de Red Sea siga funcionando
- **Integración con Home Assistant** — autodescubrimiento MQTT (10 sensores + cargador si hay Victron)
- **Búfer MQTT con reenvío** — los datos de un corte de HA nunca se pierden
- **Autodetección** — explora su red en busca de dispositivos ReefBeat durante la configuración
- **Vigilancia del modo Poseidon** — vigila el relé MQTT de [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) y devuelve los dispositivos al modo normal cuando deja de funcionar
- **Actualización automática** — consulta GitHub en busca de nuevas versiones, entidad de actualización en HA con botón «Instalar»
- **Reinicio programado** — reinicio automático de la RPi mediante cron, omitido si funciona con batería
- **Bilingüe** — interfaz FR/EN según la configuración regional del sistema

## 📋 Índice

- [Instalación rápida](#-instalación-rápida)
- [Niveles de montaje del hardware](#-niveles-de-montaje-del-hardware)
  - [Nivel 1 — Montaje básico](#nivel-1--montaje-básico)
  - [Nivel 2 — Montaje normal (recomendado)](#nivel-2--montaje-normal-recomendado)
  - [Nivel 3 — Montaje avanzado](#nivel-3--montaje-avanzado)
  - [Aumentar la autonomía](#aumentar-la-autonomía)
- [Configuración](#️-configuración)
- [Home Assistant](#-home-assistant)
- [Blueprint de prueba de batería](#-blueprint-de-prueba-automática-de-batería)
- [Notificaciones push](#-notificaciones-push-ntfysh)
- [Vigilancia del modo Poseidon](#-vigilancia-del-modo-poseidon)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Solución de problemas](#-solución-de-problemas)

---

## 🚀 Instalación rápida

```bash
curl -sL https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/install.sh | sudo bash
```

El instalador:

1. Descarga la última versión
2. Activa el I2C en la Pi si hace falta (`raspi-config nonint do_i2c 0`)
3. Instala `python3-rpi-lgpio` (compatible con Pi 5 / kernel 6.6+) y las dependencias de Python
4. Lanza el asistente interactivo, que:
   - Explora la red en busca de dispositivos ReefBeat
   - Obtiene el SSID de la Wi-Fi y las direcciones MAC de sus dispositivos
   - Detecta automáticamente el modelo de su Raspberry Pi
   - Calcula los niveles de SoC a partir de una **autonomía objetivo** (12 h, 24 h…)
   - Configura la batería, la monitorización INA226 + Victron opcional y MQTT
5. Instala y activa el servicio systemd
6. Opcionalmente, arranca el servicio de inmediato

## 🔄 Gestión del servicio

El instalador crea un servicio systemd llamado `reefbeat-energy-backup`:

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

Para reconfigurar en cualquier momento:

```bash
python3 ~/scripts/reefbeatEnergyBackup/configure.py
sudo systemctl restart reefbeat-energy-backup
```

---

## 🔧 Niveles de montaje del hardware

El sistema se construye en tres niveles, y cada uno añade funciones. Puede empezar por el nivel 1 y ampliarlo progresivamente.

### Nivel 1 — Montaje básico

<p align="center">
  <img src="docs/images/level1.png" alt="level1">
</p>

> **Objetivo**: dar respaldo por batería a las bombas durante los cortes de corriente, sin monitorización ni automatización.

#### 📦 Hardware

| Componente | Modelo sugerido | Precio aprox. |
|---|---|---|
| ![Battery](docs/images/batterie.png) **Batería LiFePO₄ 24V 60Ah** *(cargador 24V/5A incluido)* | [Kepworth 24V 60Ah](https://www.amazon.fr/dp/B0F3X3LB9K) | ~260 € |
| ![Jack connector](docs/images/jack.png) **Adaptador jack para ReefWave** | Conector jack de 5,5 × 2,1 mm a hilos pelados | ~5 € |
| ![RSRun connector](docs/images/rsrun.png) **Conector IP68 de 4 pines para ReefRun/Skimmer** | [Conector IP68 de 4 polos](https://fr.aliexpress.com/item/1005009386771716.html) | ~5 € |
| Cableado (cable rojo/negro de 2,5 mm², terminales, termorretráctil, fusible de 15A) | — | ~20 € |

**Presupuesto del nivel 1: ~290 €**

> 🔊 **Nota sobre el ruido**: el cargador incluido con la batería Kepworth lleva un ventilador de refrigeración activa relativamente ruidoso. Si piensa instalarlo cerca de una zona de estar, colóquelo más lejos (lavadero, garaje) o pase directamente al [nivel 3](#nivel-3--montaje-avanzado) con el cargador Victron Blue Smart, mucho más silencioso (refrigeración pasiva con poca carga).

#### 🔌 Esquema de cableado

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

#### 📝 Cómo funciona

El principio: **la batería está en serie entre el cargador y las cargas**. El cargador (incluido con la batería Kepworth) la mantiene constantemente a plena carga en modo de flotación, y la batería alimenta automáticamente cuando cae la red — sin conmutador ni electrónica intermedia.

- **ReefWave**: usa el conector **jack de 5,5 × 2,1 mm** (positivo en el centro)
- **ReefRun y DC Skimmer**: usan el **conector estanco IP68 de 4 pines** (la bomba incluye su propio regulador; los 24V sin regular le valen)
- El cargador incluido permanece siempre enchufado: pasa automáticamente al modo de flotación al alcanzar la plena carga

#### 🔌 Guía de fabricación de los cables

##### ReefWave — jack de 5,5 × 2,1 mm

<p align="center">
  <img src="docs/images/jack-polarity.png" alt="Jack polarity +24V center" width="200">
</p>

| Pin | Conexión |
|-----|----------|
| **Pin central** (interior) | **+24V** |
| **Casquillo exterior** | **GND (−)** |

Polaridad estándar con positivo en el centro. Suelde o engaste un cable rojo de 2,5 mm² al pin central y un cable negro al casquillo.

##### ReefRun / DC Skimmer — conector IP68 de 4 pines

<p align="center">
  <img src="docs/images/rsrun-pinout.png" alt="IP68 4-pin connector pinout" width="300">
</p>

| Pin | Color | Conexión |
|-----|-------|----------|
| **1** (rojo) | Rojo | **+24V** |
| **2** (rojo) | Rojo | **+24V** |
| **3** (blanco) | Negro | **GND (−)** |
| **4** (blanco) | Negro | **GND (−)** |

> ⚠️ **Distinción importante:**
>
> - **DC Skimmer** (un solo motor): basta con cablear los **pines 1 y 3** (+24V y GND). Los pines 2 y 4 pueden quedar sin conectar.
> - **Bomba de retorno (ReefRun)**: **debe cablear los 4 pines** — pines 1+2 para +24V, pines 3+4 para GND. La bomba de retorno consume más corriente y usa los dos pares de pines para repartir la carga. Cablear solo 2 pines puede sobrecalentar el conector.

> 🔴 **CRÍTICO — ¡compruebe con un multímetro antes de conectar a la batería!**
>
> 1. Ponga el multímetro en modo de **tensión continua**
> 2. Toque con las puntas los pines 1 (+) y 3 (−) del cable montado
> 3. Conecte un momento a la batería
> 4. Compruebe que lee de **+24V a +28V** (¡no negativo!)
> 5. Una polaridad invertida **destruirá** el controlador ReefBeat al instante
>
> **Revise dos veces cada cable antes del primer uso. No hay segunda oportunidad.**

> ⚠️ **Seguridad**: es obligatorio un **fusible de 15A** en el polo + de la batería, justo después de ella. Este calibre corresponde a la capacidad del cable de 2,5 mm² (~16A máx.) y deja un margen cómodo frente al consumo de pico habitual de ~9A (2× ReefWave 45 + ReefRun 12000 + Skimmer + Pi). En caso de cortocircuito en el lado de las cargas, es lo que salva la batería (y su casa).

> 🔧 **Problema del sensor de vaso lleno del DC Skimmer**: alimentado con la batería LiFePO₄ (26-27V en lugar de los 24V originales), el **sensor de vaso lleno del skimmer deja de ser fiable** — dispara falsas alarmas de «vaso lleno» incluso tras recalibrarlo. Es una limitación de hardware de la sonda a mayor tensión.
>
> **Solución recomendada**: añada un [convertidor reductor DC-DC LM2596](https://www.amazon.fr/dp/B0FLYNNNW) (~2€) entre el bus de la batería y solo el skimmer, ajustado a 24,0V de salida.
>
> <p align="center">
>   <img src="docs/images/lm2596.png" alt="LM2596 DC-DC buck converter" width="200">
> </p>
>
> Conéctelo al conector IP68 del skimmer (solo pines 1+3). Después recalibre el sensor del vaso con la aplicación ReefBeat, la integración [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) o la [ha-reef-card](https://github.com/Elwinmage/ha-reef-card). La ReefWave y la ReefRun siguen conectadas directamente a la batería — funcionan bien a 26-27V.

#### ✅ Lo que obtiene

- Continuidad de la alimentación durante los cortes (autonomía de ~6-12 h según sus bombas)
- Ninguna intervención necesaria cuando se va la luz
- Sin monitorización ni reducción: las bombas funcionan al 100 % hasta que la batería se agota

#### ❌ Limitaciones

- Ninguna visibilidad sobre el estado de la batería
- Sin gestión de la reducción: la batería se agota rápido y todo se apaga de golpe
- Riesgo de descargas profundas repetidas → envejecimiento acelerado

---

### Nivel 2 — Montaje normal *(recomendado)*


<p align="center">
  <img src="docs/images/level2.png" alt="level2">
</p>

> **Objetivo**: añadir la monitorización de la batería en tiempo real, la detección automática de cortes y la reducción progresiva de las bombas según el SoC. Es el nivel **recomendado** para una instalación permanente.

#### 📦 Hardware adicional (además del nivel 1)

| Componente | Modelo sugerido | Precio aprox. |
|---|---|---|
| ![INA226](docs/images/ina226.png) **Módulo INA226 0-36V/20A** (shunt de 2 mΩ integrado) | [Fasizi INA226 20A](https://www.amazon.fr/dp/B0B7MYYT2V) | ~14 € |
| ![Pi](docs/images/rpi.png) **Raspberry Pi 3 B+** (o más reciente) | [Pi 3 B+ 1GB en Kubii](https://www.kubii.com/fr/cartes-nano-ordinateurs/2119-raspberry-pi-3-modele-b-1-gb-kubii-5056561800318.html) | ~40 € |
| microSD de 16 GB clase 10 + alimentación USB para la Pi | — | ~15 € |
| Convertidor DC-DC 24V → 5V 3A para la Pi | Regulador reductor (buck) | ~8 € |
| ![Finder](docs/images/finder.png) **Relé Finder 40.61.8.230.4000** (bobina de 230V, 1 NA/NC) | [Finder 40.61](https://www.amazon.fr/dp/B003A611AE) | ~12 € |
| ![Support](docs/images/support.png) **Zócalo DIN Finder 95.95.3** | [Finder 95.95.3](https://www.amazon.fr/dp/B0018L99AC) | ~8 € |
| Carril DIN de 35 mm (10 cm) + pequeña caja eléctrica | — | ~15 € |

**Presupuesto adicional: ~112 €** — **Presupuesto acumulado del nivel 2: ~402 €**

#### 🔌 Esquema de cableado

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

#### 📝 Detalles del cableado

**Cableado del shunt INA226** (lo más importante):

El módulo INA226 debe ir **en serie en el polo + de la batería**, entre la batería y todas las cargas. Es lo que le permite medir la corriente neta que entra y sale.

```
Battery (+) ──► [IN+ shunt INA226 IN−] ──► Bus + 24V ─┬─► Charger (output)
                                                        ├─► DC-DC to Pi
                                                        ├─► ReefRun
                                                        ├─► ReefWave
                                                        └─► DC Skimmer

Battery (−) ──────────────────────────► Bus − (common)
```

El shunt ve:
- **corriente positiva** = la batería se descarga (alimenta las cargas)
- **corriente negativa** = la batería se carga (desde el cargador)

**Cableado del relé de detección de cortes**:

El Finder 40.61.8.230 es un **detector de ausencia de tensión de red**: su bobina se alimenta a 230V y sus contactos NA/NC conmutan cuando cae la red.

| Borne del zócalo 95.95.3 | Conexión |
|---|---|
| A1 | Fase 230V |
| A2 | Neutro 230V |
| 11 (común) | GND de la Pi (Pin 39) |
| 12 (NC) | Pin 37 de la Pi (GPIO 26, con pull-up interno) |

Red correcta → bobina excitada → contacto NC abierto → el GPIO lee 1 (llevado a 3,3V).
Corte → la bobina cae → el contacto NC se cierra → GPIO llevado a GND, lee 0.

**Conexiones Pi → INA226** (4 hilos):

| GPIO de la Pi | INA226 |
|---|---|
| Pin 1 (3.3V) | VCC |
| Pin 6 (GND) | GND |
| Pin 3 (GPIO 2 SDA) | SDA |
| Pin 5 (GPIO 3 SCL) | SCL |

#### ✅ Lo que obtiene

- **Monitorización en tiempo real**: tensión, corriente y potencia de la batería, SoC por conteo de culombios
- **Detección de cortes en < 1 segundo** gracias al relé
- **Reducción automática**: las ReefWave bajan al 70 %, luego al 50 % y luego al 10 % a medida que cae el SoC; el skimmer se apaga en modo supervivencia; etc.
- **Instantáneas de configuración**: al producirse el corte, la configuración original de las bombas se guarda en disco; al volver la corriente, se restaura idéntica
- **Búfer MQTT**: mientras HA está caído (lo que ocurre casi siempre en un corte real), las medidas se guardan localmente y se reenvían cuando vuelve el broker → se obtiene la **curva de descarga completa** en HA
- **Conmutación de red**: si también cae el router Wi-Fi, la Pi pasa a modo punto de acceso para seguir siendo accesible

---

### Nivel 3 — Montaje avanzado

<p align="center">
  <img src="docs/images/level3.png" alt="level3">
</p>

> **Objetivo**: añadir la monitorización remota del cargador, un disyuntor conectado para **pruebas de descarga programadas** y un respaldo 4G LTE para las notificaciones cuando todas las redes están caídas.
>
> Los tres añadidos de este nivel son **independientes** — puede instalar cualquier combinación:

| Añadido | Finalidad | ¿Se puede instalar solo? |
|---|---|---|
| 🔌 **Cargador Victron BLE** | Cargador silencioso + estado del cargador en HA | ✅ Sí |
| ⚡ **Disyuntor conectado** | Pruebas de descarga automatizadas desde HA | ✅ Sí |
| 📶 **Módulo 4G LTE** | Notificaciones + acceso a la nube de ReefBeat cuando cae la Wi-Fi | ✅ Sí |

#### 📦 Hardware adicional (además del nivel 2)

| Componente | Modelo sugerido | Precio aprox. |
|---|---|---|
| ![Charger BLE](docs/images/chargeur.png) **Victron Blue Smart IP22 24/12** *(sustituye al cargador Kepworth — silencioso + BLE)* | [Victron Blue Smart IP22 24/12](https://www.amazon.fr/dp/B08P4Z8NL6) | ~155 € |
| ![Circuit breaker](docs/images/disjoncteur.png) **Disyuntor Wi-Fi conectado de 16A con medidor** | [Tongou TO-Q-SY1-JWT](https://www.amazon.fr/dp/B08ND2RGX8) | ~30 € |
| ![SIM7600G-H](docs/images/sim7600g-h.png) **HAT 4G SIM7600G-H** *(recomendado — integrado en la Pi, RNDIS)* | [Kubii SIM7600G-H HAT](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) | ~75 € |
| ![DC-DC 5V](docs/images/dcdc-5v.png) **Módulo DC-DC 24V→5V 5A** *(necesario con el HAT SIM7600 — el USB de la batería no puede alimentar los dos)* | [DC-DC Buck 9-36V to 5.2V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) | ~2.50 € |

*O, como alternativa al SIM7600:*

| Componente | Modelo sugerido | Precio aprox. |
|---|---|---|
| ![Huawei E3372h](docs/images/huawei-e3372h-320.png) **Módem USB 4G Huawei E3372h-320** *(enchufar y listo, sin alimentación adicional)* | [Huawei E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) | ~40 € |
| **Anclaje USB desde un smartphone** *(sin hardware adicional, teléfono alimentado por el USB de la RPi)* | — | 0 € |

**Presupuesto adicional máximo: ~262 €** (los tres con SIM7600) — **Presupuesto acumulado del nivel 3: ~664 €**

#### 🔌 Esquema de cableado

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

#### 📝 Detalles

**Disyuntor Tongou TO-Q-SY1-JWT**:

Un disyuntor modular para carril DIN controlado por Wi-Fi (protocolo Tuya, integrable en HA mediante [Local Tuya](https://github.com/rospogrigio/localtuya) o la integración oficial Tuya Cloud). Además ofrece medidas en tiempo real de kWh / V / A — útil para comprobar que el cargador pasa a batería al simular un corte.

**Cableado**: el disyuntor se instala **justo antes** del cargador Victron y del relé Finder. Cuando lo apaga desde HA, es exactamente como un corte de corriente real:

- El cargador deja de suministrar energía
- El relé Finder ve la ausencia de tensión → el contacto conmuta
- La Pi ve el corte por el GPIO y activa de inmediato la reducción

**Cargador Victron Blue Smart IP22 24/12 (con BLE)**:

Sustituye al cargador Kepworth incluido con la batería. Además de añadir Bluetooth Low Energy, **es notablemente más silencioso**: refrigeración pasiva con poca carga; el ventilador solo arranca a plena carga por encima de 8A. Ideal si el sistema se instala en una zona de estar.

Publica en HA:
- Estado del cargador (`storage` / `bulk` / `absorption` / `float`)
- Tensión y corriente de salida en tiempo real
- Códigos de error (sobrecalentamiento, tensión de batería fuera de rango…)

Configuración: obtenga la **clave de cifrado** en la aplicación VictronConnect (Settings → Product Info → Instant Readout → «Show») e introdúzcala en el asistente de configuración.

**HAT 4G SIM7600G-H** *(recomendado)*:

<p align="center">
  <img src="docs/images/sim7600g-h.png" alt="SIM7600G-H 4G HAT" width="300">
</p>

El [HAT SIM7600G-H](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) (~75€) se conecta a la Raspberry Pi por USB. LTE Cat4 a 150 Mbps, bandas globales, con posicionamiento GNSS.

El asistente lo configura automáticamente en **modo RNDIS** — el módulo aparece como una interfaz de red USB (`usb0`) con DHCP. Tras la configuración inicial no hacen falta PPP, QMI ni comandos AT para los datos.

**Primera configuración** (la realiza el asistente):
1. Configurar el APN: `AT+CGDCONT=1,"IP","your_apn"`
2. Pasar a RNDIS: `AT+CUSBPIDSWITCH=9011,1,1`
3. El módulo se reinicia → aparece `usb0` con IP por DHCP

Tras la configuración inicial, el módulo arranca automáticamente en modo RNDIS en cada inicio de la RPi — totalmente autónomo.

> ⚡ **Nota sobre la alimentación**: el puerto USB integrado de la batería puede alimentar la Pi sola (~2,1A), pero **no la Pi y el HAT SIM7600 a la vez**. Con el SIM7600, alimente la RPi por USB a través de un [módulo reductor DC-DC 24V→5V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) (~2.50€) conectado al bus de +24V de la batería.

**Prueba:** `python3 test_sim7600.py` ejecuta un diagnóstico completo (puerto serie, SIM, señal, red, conectividad).

**Monitorización LTE**: cada 10 minutos (configurable), el sistema consulta el módem mediante comandos AT y publica en HA: intensidad de señal (dBm), calidad de señal, operador, tipo de red (4G/3G/2G), estado de la SIM, modelo del módem, firmware, IMEI, IP y estado de la conectividad.

##### Alternativa Huawei E3372h-320

<p align="center">
  <img src="docs/images/huawei-e3372h-320.png" alt="Huawei E3372h-320" width="300">
</p>

El [E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) (~40€) es una opción más sencilla, de enchufar y listo. Basta con conectarlo al puerto USB de la Pi con una tarjeta SIM activa — crea una interfaz Ethernet virtual (`eth1`), sin configuración. Interfaz web HiLink en `http://192.168.8.1`.

> 🔑 **PIN de la SIM**: durante la configuración, el asistente detecta si la SIM requiere un PIN, lo introduce y propone **desactivarlo de forma permanente**. Muy recomendable — sin ello, el módem no puede reconectarse tras un ciclo de alimentación.

##### Alternativa con anclaje USB

Si no quiere comprar un módem, puede usar un **smartphone conectado por USB** como módem 4G/5G. Active el anclaje USB en el teléfono (Ajustes → Red → Zona Wi-Fi → Anclaje USB), conéctelo a la RPi y el asistente lo detectará. El teléfono se alimenta por USB desde la RPi (que funciona con batería), así que sigue cargado durante el corte.

**Pasarela de internet 4G para los dispositivos ReefBeat** *(las tres opciones LTE)*: cuando el punto de acceso de la RPi está activo, la RPi actúa como router NAT — reenvía por 4G el tráfico de internet de los dispositivos ReefBeat (conectados al punto de acceso). La **aplicación móvil de Red Sea sigue funcionando** durante un corte de corriente.

#### ✅ Lo que obtiene

- **Control remoto de la red eléctrica** que alimenta la batería, desde HA
- **Pruebas de descarga programadas**: véase la [sección del blueprint](#-blueprint-de-prueba-automática-de-batería)
- **Visibilidad completa del cargador** (modo, corriente, errores)
- **Medida del consumo total** en kWh mediante el disyuntor Tongou
- **Notificaciones incluso cuando todo está caído** gracias al 4G LTE
- **La aplicación móvil de Red Sea sigue funcionando** durante los cortes (pasarela 4G)
- **Telemetría LTE en HA** — señal, operador, tipo de red, estado de la SIM, IMEI

---

### Aumentar la autonomía

<p align="center">
  <img src="docs/images/level3_upgraded.png" alt="level3_upgraded">
</p>

> **Objetivo**: duplicar (o más) la capacidad de la batería para cortes más largos.

El método más sencillo y seguro es añadir una o varias **baterías idénticas en paralelo**. Las baterías LiFePO₄ con BMS interno (como la Kepworth 24V 60Ah) admiten de forma nativa el funcionamiento en paralelo.

#### 📦 Hardware por batería adicional

| Componente | Precio aprox. |
|---|---|
| 1× batería LiFePO₄ 24V 60Ah idéntica | ~260 € |
| 2× cables de interconexión de 2,5 mm² (50 cm rojo + 50 cm negro, con terminales) | ~10 € |
| 1× **fusible de 15A** en línea (uno por batería adicional) | ~3 € |

**Presupuesto por cada +60 Ah: ~273 €**

#### 🔌 Esquema de cableado en paralelo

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

#### 📝 Reglas importantes

1. **Solo baterías idénticas**: misma marca, mismo modelo e, idealmente, misma antigüedad. Mezclar baterías de distinta capacidad o edad sobrecarga a la más débil → envejecimiento acelerado.
2. **Equilibrado inicial**: antes de conectarlas en paralelo, cargue cada batería por separado al 100 % y compruebe que están a la misma tensión (±0,1V). De lo contrario, la igualación se hará con una corriente elevada entre baterías → riesgo de fundir los terminales.
3. **Cables de igual sección**: si una batería tiene un cable más largo o más fino, se descargará menos → desequilibrio permanente.
4. **Un fusible por batería**, no un único fusible común: si una batería falla, solo se aísla esa.
5. **Sin cambios en el shunt INA226**: sigue en el bus común y ve la corriente **total** de las dos baterías — justo lo que se quiere para el SoC.

#### 📊 Capacidades acumuladas y autonomías estimadas

Para una instalación típica (2× ReefWave 45 + 1× ReefRun 12000 + DC Skimmer + Pi):

| Configuración | Capacidad útil | Autonomía objetivo de 24 h |
|---|---|---|
| 1× 60 Ah | 1228 Wh | alcanzable (32 h estimadas) |
| 2× 60 Ah | 2457 Wh | holgada (más de 60 h estimadas) |
| 3× 60 Ah | 3686 Wh | de lujo (más de 90 h) |

> ⚠️ Vuelva a ejecutar el asistente `configure.py` después de añadir una batería para actualizar la capacidad total en `config.json`. El cálculo de escenarios la tendrá en cuenta automáticamente.

---

## ⚙️ Configuración

El asistente `configure.py` es interactivo y bilingüe (FR/EN según la configuración regional). Guía por varios pasos:

1. **Red** — confirmación del SSID de la Wi-Fi (leído de NetworkManager)
2. **Detección de dispositivos ReefBeat** — exploración automática de la subred y selección de los dispositivos que se van a respaldar
3. **Detección de cortes** — GPIO del relé (recomendado) o monitorización de la corriente
4. **Batería** — capacidad del conjunto (Ah)
5. **Monitorización** — INA226 (obligatorio, autodetectado en el I2C) + Victron BLE (opcional)
6. **Modo de respaldo** — a elegir entre:
   - **Auto** (recomendado): fije una autonomía objetivo; el asistente detecta la Pi, pregunta por las cargas auxiliares y calcula los niveles de SoC y las intensidades óptimos
   - **Simple**: una única velocidad de respaldo para todo
7. **MQTT** — parámetros de conexión a Home Assistant
8. **Notificaciones push** — tema de ntfy.sh + respaldo 4G LTE (E3372h o anclaje) + pasarela NAT
   Después, la **vigilancia del modo Poseidon**, opcional
9. **Reinicio programado** — reinicio automático de la RPi mediante cron (omitido si funciona con batería)
10. **Intervalo de sondeo**

El resultado se guarda en `config.json` y se puede editar a mano si hace falta.

---

## 🏠 Home Assistant

### Sensores publicados automáticamente

Todos los sensores aparecen automáticamente en HA una vez publicadas las configuraciones de descubrimiento MQTT.

| Sensor | Descripción |
|---|---|
| `sensor.reef_battery_voltage` | Tensión de la batería (V) |
| `sensor.reef_battery_current` | Corriente (A, + = descarga) |
| `sensor.reef_battery_power` | Potencia (W) |
| `sensor.reef_battery_soc` | Estado de carga (%) |
| `sensor.reef_battery_power_state` | mains / battery |
| `sensor.reef_battery_pump_intensity` | Intensidad media de las bombas (%) |
| `sensor.reef_battery_runtime` | Autonomía estimada (h) — muestra siempre «si la corriente se cortara ahora» |
| `sensor.reef_battery_outage_duration` | Duración del corte en curso (min) |
| `sensor.reef_battery_network_mode` | client / rejoin / hotspot |
| `sensor.reef_battery_monitor_source` | ina226 |

**Si Victron BLE está configurado** (nivel 3):

| Sensor | Descripción |
|---|---|
| `sensor.reef_battery_charger_voltage` | Tensión de salida del cargador (V) |
| `sensor.reef_battery_charger_current` | Corriente de salida del cargador (A) |
| `sensor.reef_battery_charger_state` | bulk / absorption / float / storage |
| `sensor.reef_battery_charger_error` | no_error / … |
| `sensor.reef_battery_charger_power` | Potencia de salida del cargador (W) |

**Marcadores estables.** Cada sensor de medida anterior lleva un atributo `reef_role` (`battery_power`, `battery_soc`, `power_state`, `runtime`, `charger_power`…): [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) y el blueprint de prueba de batería encuentran las entidades gracias a él, así que renombrar una entidad en Home Assistant no rompe nada. El sensor de intensidad de las bombas lleva además un atributo `controllers` que enumera las bombas que gobierna este servicio (nombre del dispositivo, identificador de hardware y canal de una bomba ReefRun): la tarjeta muestra esas bombas en su vista de flujos de energía y sigue la lista después de volver a ejecutar `configure.py` y reiniciar el servicio.

**Si el 4G LTE está configurado** (nivel 3):

| Sensor | Descripción |
|---|---|
| `sensor.reef_battery_lte_signal` | Intensidad de señal (dBm) |
| `sensor.reef_battery_lte_signal_quality` | Calidad de señal (escala RSSI 0-31) |
| `sensor.reef_battery_lte_operator` | Nombre del operador (p. ej. Orange F) |
| `sensor.reef_battery_lte_network_type` | Tipo de red (LTE/HSPA+/EDGE/GSM) |
| `sensor.reef_battery_lte_sim_status` | Estado de la SIM (ready/pin_required/absent) |
| `sensor.reef_battery_lte_connected` | Internet accesible por 4G (ON/OFF) |
| `sensor.reef_battery_lte_ip` | Dirección IP de la interfaz LTE |
| `sensor.reef_battery_lte_model` | Modelo del módem |
| `sensor.reef_battery_lte_manufacturer` | Fabricante del módem |
| `sensor.reef_battery_lte_firmware` | Versión de firmware del módem |
| `sensor.reef_battery_lte_imei` | IMEI del módem |

Los sensores LTE se actualizan cada 10 minutos (configurable con `lte_monitor.check_interval_min` en `config.json`).

### Búfer MQTT

Durante un corte, HA y el broker MQTT casi nunca están disponibles (dependen de la misma red eléctrica). El servicio escribe todas las medidas en `/var/lib/reefbeat-energy-backup/mqtt/messages.jsonl` y las reenvía automáticamente cuando vuelve el broker → se obtiene la curva completa a posteriori, sin huecos.

Configuración opcional en `config.json`:

```json
"mqtt": {
  "buffer_dir": "/var/lib/reefbeat-energy-backup/mqtt",
  "buffer_retention_days": 7
}
```

---

## 🔀 Conmutación de red — flujo completo

Cuando se detecta un corte de corriente y cae el router de casa, esta es la secuencia completa:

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

## 📱 Notificaciones push (ntfy.sh)

Reciba alertas directamente en su teléfono sin Home Assistant, con el servicio gratuito [ntfy.sh](https://ntfy.sh).

**Puesta en marcha:**
1. Instale la aplicación ntfy ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [iOS](https://apps.apple.com/app/ntfy/id1625396347))
2. Suscríbase a su tema (configurado durante el asistente)
3. Eso es todo — las notificaciones se envían automáticamente al producirse un corte

**Eventos notificados** (solo durante los cortes):
- ⚡ Corte de corriente detectado (con SoC y autonomía estimada)
- ✅ Corriente restablecida (con la duración del corte)
- 🟡🟠🔴 Cambios de nivel de las bombas (eco → supervivencia → crítico)
- 🚨 Batería en nivel crítico (alertas repetidas cada 60 s)
- 📡 Estado de la conmutación de red

**Prioridades:** corte = `high` (sonido), crítico = `urgent` (alarma persistente), información = `default` (silenciosa)

**Prueba desde la línea de órdenes:**

```bash
python3 test_notif.py                     # Simple test
python3 test_notif.py --type outage       # Simulate power outage
python3 test_notif.py --type critical     # Simulate critical battery (alarm)
python3 test_notif.py --type restored     # Simulate power restored
python3 test_notif.py --lte              # Force send via 4G modem
python3 test_notif.py --message "Hello"   # Custom message
```

---

## 🔱 Vigilancia del modo Poseidon

El [modo Poseidon](https://github.com/Elwinmage/ha-reefbeat-component/blob/main/doc/es/poseidon.es.md#modo-poseidon) dirige sus dispositivos ReefBeat a un relé MQTT dentro de Home Assistant. Si ese relé deja de funcionar, los dispositivos pierden la nube de Red Sea. Este servicio vigila el relé desde fuera y devuelve los dispositivos al broker de Red Sea.

| Situación | Qué hace |
|---|---|
| El relé responde y al menos un dispositivo intercambia con Red Sea | Nada: mantiene al día la lista de dispositivos y sus claves |
| Nada está en modo Poseidon | Nada |
| Sin respuesta, o sin tráfico alguno | Notifica y vuelve a comprobar tras `retry_delay_min` |
| Sigue fallando, broker de Red Sea accesible | **Todos** los dispositivos vuelven al modo normal, y después una notificación que los nombra |
| Sigue fallando, broker de Red Sea inaccesible | Nada, no se tocan los dispositivos: no hay Internet |
| El punto de acceso está a punto de arrancar | Antes, todos los dispositivos vuelven al modo normal, sin comprobación alguna: en el punto de acceso no pueden alcanzar el relé. Las comprobaciones se pausan hasta que el punto de acceso se detiene |

Un dispositivo en mantenimiento nunca hace cambiar a los demás: basta con que un dispositivo hable. En el peor de los casos, los dispositivos vuelven unos 20 minutos después de un fallo, lo que deja margen para un reinicio de Home Assistant. La vigilancia nunca activa el modo Poseidon: eso lo vuelve a hacer usted desde Home Assistant, una vez reparado.

### Puesta en marcha

`python3 configure.py` lo pregunta; también puede editar `config.json`:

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

`port` y `key` proceden de *Poseidon > Configurar > Ajustes de Poseidon* en Home Assistant. Pruébelos con:

```bash
python3 poseidon_watchdog.py --config config.json status
```

Después reinicie el servicio. La caché contiene las claves de sus dispositivos, por lo que se escribe legible solo por su propietario. `config.json` contiene la clave de la vigilancia: manténgalo en privado.

> [!NOTE]
> Una instalación actualizada desde una versión anterior necesita el paquete `cryptography`: `pip3 install --break-system-packages cryptography`. Sin él, la vigilancia queda desactivada y el registro lo indica.

> [!NOTE]
> Solo los dispositivos del respaldo pueden unirse al punto de acceso (lista blanca de MAC). Un dispositivo en modo Poseidon que esté fuera de alcance antes de que arranque, y que no figure en su lista de respaldo, se queda en el relé hasta que vuelva la red de casa; la notificación lo nombra.

Para vigilar el relé sin el hardware de respaldo de energía, ejecute el módulo solo en cualquier máquina con Python y `cryptography`: `python3 poseidon_watchdog.py --config config.json run`.

---

## 🤖 Blueprint de prueba automática de batería

> **Disponible solo con el nivel 3** (requiere el disyuntor Tongou).

Este blueprint de Home Assistant lanza periódicamente una **prueba de descarga real**: corta el disyuntor de red durante 40 minutos, observa la curva de descarga y la compara con la previsión calculada por el escenario.

### Cómo funciona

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

### Instalación del blueprint

1. En Home Assistant, vaya a **Configuración → Automatizaciones y escenas → Planos**
2. Haga clic en **Importar plano** (abajo a la derecha)
3. Pegue esta URL:
   ```
   https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/refs/heads/main/blueprints/reef_battery_test.yaml
   ```
4. Haga clic en **Vista previa** y luego en **Importar plano**
5. Vaya a **Automatizaciones → Crear automatización → Crear a partir de un plano**
6. Seleccione **reefbeat⚡Backup — Battery Test**
7. Rellene: horario, persona, servicio de notificación, interruptor del disyuntor, sensores de SoC/tensión/potencia, capacidad de la batería, duración de la prueba, tolerancia y umbral de tensión de emergencia

### Precauciones importantes

⚠️ **No lance nunca una prueba sin nadie en casa**: si la batería está en mal estado o el escenario está mal calibrado, la prueba podría provocar la parada total de las bombas pasados los 40 minutos. Una persona debe poder intervenir manualmente.

⚠️ **Primer uso**: haga primero una prueba **manual** (baje el disyuntor a mano durante 5-10 min) para comprobar que todo el sistema reacciona correctamente antes de programar pruebas automáticas de 40 min.

⚠️ **Horario**: evite las horas de alimentación de peces y corales. Elija una franja tranquila.

---

## 📁 Estructura del proyecto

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

## 🔧 Herramientas de línea de órdenes

| Orden | Descripción |
|-------|-------------|
| `python3 configure.py` | Reconfigurar (volver a ejecutar el asistente) |
| `python3 test_reefbeat.py` | Probar la comunicación con los dispositivos ReefBeat |
| `python3 test_reefbeat.py --read` | Leer el estado actual de todos los dispositivos |
| `python3 test_reefbeat.py --test-all` | Ciclo de prueba completo (leer → cambiar → verificar → restaurar) |
| `python3 test_sim7600.py` | Probar el módulo 4G SIM7600G-H (puerto serie, SIM, señal, conectividad) |
| `python3 test_notif.py` | Probar las notificaciones push |
| `python3 update.py` | Buscar actualizaciones |
| `python3 update.py --install` | Instalar la actualización disponible |
| `python3 ble_scan.py` | Buscar dispositivos Victron BLE |
| `python3 setup.py --check` | Verificar las dependencias y el hardware |

---

## ⏰ Reinicio programado

El asistente puede programar un reinicio automático de la RPi mediante cron para prevenir problemas de estabilidad a largo plazo (fugas de memoria, procesos zombi). El reinicio se **omite automáticamente si el sistema funciona con batería** — comprueba el GPIO del relé antes de reiniciar.

Ejemplo de configuración (mediante el asistente):
- Intervalo: cada día (configurable de 1 a 30 días)
- Hora: 01:00 (cualquier HH:MM)
- Tarea cron: `/etc/cron.d/reefbeat-reboot`
- Script de comprobación: `/usr/local/bin/reefbeat-reboot-check.sh`

Para desactivarlo manualmente:

```bash
sudo rm /etc/cron.d/reefbeat-reboot
```

---

## 🔄 Actualizaciones

### Desde Home Assistant

Una entidad `update` aparece automáticamente en HA (`update.reef_battery_update`). Muestra la versión actual y la más reciente, con un botón **Instalar** cuando hay una actualización disponible — igual que cualquier complemento de HA.

El servicio consulta GitHub cada 6 horas (configurable). Tras hacer clic en «Instalar», se descarga la actualización, se hace una copia de seguridad de config.json y el servicio se reinicia automáticamente.

### Desde la línea de órdenes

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

## 🔌 Power Flow Card Plus (panel opcional)

> [!TIP]
> [ha-reef-card](https://github.com/Elwinmage/ha-reef-card/blob/main/doc/es/energybackup.es.md#respaldo-de-energía) dibuja esta vista por sí sola: sin YAML ni sensor de plantilla. La configuración manual que sigue solo sirve para un panel propio.

<p align="center">
  <img src="docs/images/power-flow-card.png" alt="Powerflow Card center">
</p>

Puede visualizar los flujos de energía del sistema de batería en un panel de Home Assistant con [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) (*Configuración > Marketplace*).

La tarjeta muestra en tiempo real los flujos de energía entre la red (mains), la batería y cada bomba (ReefWave, bomba de retorno ReefRun, DC Skimmer), con iconos dinámicos que cambian según el estado de la bomba.

> 💡 **Con [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) no hay que escribir a mano nada de lo que sigue.** Elija el dispositivo `Reef Battery Backup` en la tarjeta: encuentra los sensores del servicio y sus bombas, y configura Power Flow Card Plus por sí sola (Power Flow Card Plus tiene que estar instalada igualmente; la tarjeta enlaza a ella cuando falta). La configuración manual que sigue es para un panel sin ha-reef-card.

#### Sensores de plantilla para los nodos de las bombas

Añada estos sensores de plantilla a su `configuration.yaml` para agregar las velocidades de las bombas para Power Flow Card. Adapte los identificadores de entidad a sus dispositivos:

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

#### Iconos dinámicos mediante `config-template-card`

`power-flow-card-plus` solo admite un icono estático por nodo `individual` ([discusión n.º 355](https://github.com/flixlix/power-flow-card-plus/discussions/355)). Para cambiar los iconos según el estado de la bomba (`redsea:gyre-off/min/med/max`, `redsea:pump-on/off`, `redsea:skimmer-on/off`), envuelva la tarjeta con [`config-template-card`](https://github.com/iantrich/config-template-card) (*Configuración > Marketplace*): el envoltorio reevalúa las variables `${...}` cada vez que una entidad listada cambia de estado y pasa la configuración final a la tarjeta hija.

Ejemplo completo que funciona (adapte los identificadores de entidad a sus dispositivos):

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

Notas sobre los valores:

- **Batería**: `sensor.reef_battery_backup_puissance` es positivo mientras la batería se descarga, que es lo que Power Flow Card Plus espera de una entidad de batería única. **No** ponga `invert_state: true`: la carga y la descarga se invertirían y el nodo del acuario se quedaría en 0 W durante un corte.
- **Red**: la entidad `grid` debe ser una potencia en W. `sensor.reef_battery_backup_puissance_chargeur` solo existe con un cargador Victron (nivel 3); sin él, omita el bloque `grid`. El cargador alimenta tanto la batería como las bombas, así que la tarjeta muestra `potencia del cargador − carga de la batería` en el nodo del acuario.
- **Topología** (Power Flow Card Plus 0.5.0 y posteriores): `topology: battery_hub` corresponde al cableado de este respaldo, donde la batería está en el bus entre el cargador y las bombas (un SAI de continua: todas las cargas pasan por la batería). La tarjeta dibuja entonces red → batería → acuario, y nunca un hilo red → acuario que se salte la batería. Las versiones anteriores ignoran la opción y dibujan la disposición `standard`. No use `isolated_battery`: elimina el hilo red ↔ batería, que es el que usa el cargador.
- **Acuario**: el valor del nodo `home` lo calcula la tarjeta. Su `entity` (el contador de energía consumida) es solo lo que abre un clic en el nodo.
- **Bombas ReefRun**: las entidades `number` de velocidad se usan directamente; no hace falta sensor de plantilla para ellas.

> 💡 Los iconos `redsea:gyre-*`, `redsea:pump-*` y `redsea:skimmer-*` proceden del paquete de iconos personalizados de [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component).

---

## ⚠️ Importante: ReefWave y sincronización con la nube

> **Las ReefWave son «esclavas de la nube»** — son los únicos dispositivos ReefBeat controlados por la nube de Red Sea y no localmente.

Cuando reefbeat⚡Backup modifica el programa de olas de una ReefWave durante un corte (reducción de la intensidad, paso a flujo uniforme), usa la **API HTTP local**, que funciona perfectamente — el dispositivo cambia de comportamiento de inmediato.

Sin embargo, **la nube de Red Sea y la aplicación móvil no se enteran de este cambio**. La nube sigue creyendo que la ReefWave ejecuta su programación original. Esto significa:

**Durante un corte:**
- ✅ La ReefWave funciona físicamente a la intensidad reducida (la API local funciona)
- ✅ Home Assistant ve el estado correcto (lo lee directamente del dispositivo)
- ⚠️ La aplicación móvil ReefBeat muestra la programación antigua (la lee de la nube)

**Cuando vuelve la corriente:**
- ✅ reefbeat⚡Backup restaura el programa de olas original a partir de su instantánea
- ✅ El dispositivo, Home Assistant y la aplicación móvil vuelven a estar sincronizados
- ✅ No hace falta ninguna intervención manual

**En la práctica**, no es un problema: durante un corte no se gestionan los programas de olas desde la aplicación. Lo importante es que las bombas funcionen físicamente a la intensidad adecuada y que todo se restaure correctamente cuando vuelva la corriente.

> 💡 Esta limitación solo afecta a la ReefWave. Las ReefRun (bombas de retorno, skimmers) se controlan localmente y permanecen sincronizadas con la aplicación en todo momento.

---

## 🐛 Solución de problemas

Problemas habituales:

- `Failed to add edge detection` → instale `python3-rpi-lgpio`
- El INA226 lee `0.000A` → compruebe que el shunt está cableado en serie
- Victron `'Scanner' has no attribute 'scan'` → versión de `victron-ble` incompatible
- Faltan los sensores del descubrimiento MQTT → compruebe las credenciales y `base_topic`
- `runtime_h` muestra `-1.0` → actualice a la última versión (corregido)

---

## 📜 Licencia

MIT
