# reefbeat⚡Backup

> Parte do [**ecossistema de projetos ReefTech**](https://elwinmage.github.io/reeftank/pt.html)
>
> <a href="https://elwinmage.github.io/elwintech/pt/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> O ReefTech é o polo de aquário do [**ElwinTech**](https://elwinmage.github.io/elwintech/pt/) — toda a casa no Home Assistant, com a sua vista 3D animada.
<p align="center">
  <img src="icon.png"  width="50%"/>
</p>

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/reefbeatEnergyBackup.svg?style=flat-square)](https://github.com/Elwinmage/reefbeatEnergyBackup/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

# Supported Languages: [<img src="https://flagicons.lipis.dev/flags/4x3/gb.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.md) [<img src="https://flagicons.lipis.dev/flags/4x3/fr.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.fr.md) [<img src="https://flagicons.lipis.dev/flags/4x3/de.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.de.md) [<img src="https://flagicons.lipis.dev/flags/4x3/es.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.es.md) [<img src="https://flagicons.lipis.dev/flags/4x3/it.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.it.md) [<img src="https://flagicons.lipis.dev/flags/4x3/nl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.nl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pl.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pl.md) [<img src="https://flagicons.lipis.dev/flags/4x3/pt.svg" width="5%"/>](https://github.com/Elwinmage/reefbeatEnergyBackup/blob/main/README.pt.md)

---
Sistema autónomo de monitorização e gestão de uma bateria de reserva para aquários de recife Red Sea (ReefWave, ReefRun, DC Skimmer, DC Pump).

<!-- ecosystem:start -->

## Projetos relacionados

Os projetos ReefTech encaixam-se entre si: as integrações trazem o seu equipamento para o Home Assistant, o cartão mostra-o e comanda-o, e o backup mantém-no a funcionar durante um corte. Cada um funciona também sozinho.

<p align="center"><a href="https://elwinmage.github.io/reeftank/"><img src="https://raw.githubusercontent.com/Elwinmage/reeftank/main/assets/flower/ecosystem-flower.png" width="480" alt="ReefTech project ecosystem" /></a></p>

<table>
  <tr>
    <th width="100px"></th>
    <th>Projeto</th>
    <th>Função</th>
    <th>Funciona com</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/main/icon.png" width="64" alt="ha-reefbeat-component" /></td>
    <td>🐠<br /><a href="https://github.com/Elwinmage/ha-reefbeat-component"><b>ha-reefbeat-component</b></a></td>
    <td>Aparelhos Red Sea ReefBeat, comandados localmente sem cloud: ReefATO+, ReefControl, ReefControl-Power, ReefDose, ReefLed, ReefMat, ReefRun e ReefWave.<br />blueprint de alertas para modos anómalos, calibrações e bateria fraca. <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Elwinmage/ha-reefbeat-component/refs/heads/main/blueprints/automation/redsea_alerts.en.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled." /></a></td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-aquamedic-component/main/icon.png" width="64" alt="ha-aquamedic-component" /></td>
    <td>🌊<br /><a href="https://github.com/Elwinmage/ha-aquamedic-component"><b>ha-aquamedic-component</b></a></td>
    <td>Bombas Aqua Medic através da API cloud Gizwits: bombas de circulação EcoDrift e SmartDrift, bombas DC Runner de retorno e do escumador, bombas doseadoras Reefdoser EVO 1, EVO 3 e EVO 5.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-vson-component/main/icon.png" width="64" alt="ha-vson-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-vson-component"><b>ha-vson-component</b></a></td>
    <td>Alimentadores automáticos VSON através da API cloud VSON: o alimentador WP8621 (alimentar, bateria, aviso de pouca comida) e deteção genérica de qualquer outro dispositivo VSON. O WP8621 também pode funcionar totalmente local com ESPHome.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-maintenance-component/main/icon.png" width="64" alt="ha-reef-maintenance-component" /></td>
    <td>🐙<br /><a href="https://github.com/Elwinmage/ha-reef-maintenance-component"><b>ha-reef-maintenance-component</b></a></td>
    <td>Acompanhamento da limpeza e do desgaste do equipamento que o Home Assistant não consegue interrogar: bombas de circulação, bombas de retorno, escumadores, reatores, tudo o que trata à mão.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-card/main/icon.png" width="64" alt="ha-reef-card" /></td>
    <td>🪸<br /><a href="https://github.com/Elwinmage/ha-reef-card"><b>ha-reef-card</b></a></td>
    <td>Vista gráfica interativa de cada aparelho no seu painel, e a única forma de editar os programas avançados. Lê as três integrações através do contrato <code>reef_role</code> comum, sem configuração do lado do cartão. Desenha também os fluxos de energia do reefbeatEnergyBackup. O seu cartão de aquário dá vida ao seu aquário com o ha-reeftank-component.</td>
    <td>as quatro integrações, e o ha-reeftank-component para o aquário</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reeftank-component/main/icon.png" width="64" alt="ha-reeftank-component" /></td>
    <td>🐟<br /><a href="https://github.com/Elwinmage/ha-reeftank-component"><b>ha-reeftank-component</b></a></td>
    <td>Uma imagem viva do seu aquário no painel: a sua foto, iluminada pelas suas lâmpadas reais, com peixes e corais animados, e os seus dispositivos e entidades. Guarda os aquários e a sua fauna, regista as alimentações.</td>
    <td>ha-reef-card</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reeftank-catalog/main/icon.png" width="64" alt="reeftank-catalog" /></td>
    <td>🐡<br /><a href="https://github.com/Elwinmage/reeftank-catalog"><b>reeftank-catalog</b></a></td>
    <td>Peixes, corais e texturas do cartão de aquário, transferidos e mantidos atualizados pelo ha-reeftank-component.</td>
    <td>ha-reeftank-component</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reef-colorimeter/main/icon.png" width="64" alt="reef-colorimeter" /></td>
    <td>🧪<br /><a href="https://github.com/Elwinmage/reef-colorimeter"><b>reef-colorimeter</b></a></td>
    <td>Uma câmara impressa em 3D e uma câmara ESP32-S3 que leem no lugar do olho os testes colorimétricos da água (nitrato, nitrito, iodo…), sozinhas ou a partir do Home Assistant. Valores registados no ha-reeftank-component, com a sua tendência e a dose que uma ReefDose ou um Reefdoser EVO em doseamento assistido propõe a partir deles, aplicada depois do seu sim.</td>
    <td>ha-reeftank-component, e ha-reefbeat-component ou ha-aquamedic-component para o doseamento assistido</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/ha-reef-blueprints/main/icon.png" width="64" alt="ha-reef-blueprints" /></td>
    <td>🐬<br /><a href="https://github.com/Elwinmage/ha-reef-blueprints"><b>ha-reef-blueprints</b></a></td>
    <td>Blueprints de automação comuns a todo o ecossistema: manutenções em atraso encontradas pelo contrato <code>reef_role</code>, aparelhos que ficaram inacessíveis, um teste periódico dos aquecedores e uma vigilância dos relés. Oito idiomas.</td>
    <td>as quatro integrações</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/icon.png" width="64" alt="reefbeatEnergyBackup" /></td>
    <td>⚡<br /><b>reefbeatEnergyBackup</b><br /><i>(este repositório)</i></td>
    <td>Backup por bateria em caso de corte. Um pack 24V LiFePO₄ comandado por um Raspberry Pi, com degradação progressiva da velocidade das bombas conforme o estado de carga.</td>
    <td>sozinho, ou a par do ha-reefbeat-component e do ha-reef-card</td>
  </tr>
</table>

Estão todos documentados em conjunto na [página do projeto ReefTech](https://elwinmage.github.io/reeftank/).

<!-- ecosystem:end -->

## ⚡ Funcionalidades

- **Monitorização da bateria** por INA226 (I2C, principal) + Victron BLE (auxiliar opcional para o estado do carregador)
- **Deteção instantânea de cortes** através de um relé de 230 V num GPIO
- **Redução progressiva das bombas** — níveis baseados no SoC, calculados automaticamente a partir de uma autonomia pretendida
- **Controlo por dispositivo** — cada ReefWave / ReefRun / Skimmer tem a sua própria intensidade por nível
- **Failover de rede em 3 níveis** — Wi-Fi normal → religação → hotspot autónomo
- **Notificações push** — através do [ntfy.sh](https://ntfy.sh) (gratuito, sem conta) + recurso 4G LTE
- **Gateway de internet 4G** — quando o hotspot está ativo, encaminha o tráfego ReefBeat por 4G para que a aplicação móvel Red Sea continue a funcionar
- **Integração com o Home Assistant** — autodescoberta MQTT (10 sensores + carregador se houver Victron)
- **Buffer MQTT com reenvio** — os dados de uma falha do HA nunca se perdem
- **Deteção automática** — procura na sua rede os dispositivos ReefBeat durante a configuração
- **Vigilância do modo Poseidon** — vigia o relay MQTT do [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) e devolve os dispositivos ao modo normal quando ele falha
- **Atualização automática** — verifica no GitHub se há novas versões, entidade de atualização no HA com botão «Instalar»
- **Reinício programado** — reinício automático da RPi por cron, ignorado se estiver a bateria
- **Bilingue** — interface FR/EN conforme o idioma do sistema

## 📋 Índice

- [Instalação rápida](#-instalação-rápida)
- [Níveis de montagem do hardware](#-níveis-de-montagem-do-hardware)
  - [Nível 1 — Montagem básica](#nível-1--montagem-básica)
  - [Nível 2 — Montagem normal (recomendada)](#nível-2--montagem-normal-recomendada)
  - [Nível 3 — Montagem avançada](#nível-3--montagem-avançada)
  - [Aumentar a autonomia](#aumentar-a-autonomia)
- [Configuração](#️-configuração)
- [Home Assistant](#-home-assistant)
- [Blueprint de teste da bateria](#-blueprint-de-teste-automático-da-bateria)
- [Notificações push](#-notificações-push-ntfysh)
- [Vigilância do modo Poseidon](#-vigilância-do-modo-poseidon)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Resolução de problemas](#-resolução-de-problemas)

---

## 🚀 Instalação rápida

```bash
curl -sL https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/main/install.sh | sudo bash
```

O instalador:

1. Descarrega a versão mais recente
2. Ativa o I2C na Pi se necessário (`raspi-config nonint do_i2c 0`)
3. Instala `python3-rpi-lgpio` (compatível com Pi 5 / kernel 6.6+) e as dependências Python
4. Lança o assistente interativo, que:
   - Procura na rede os dispositivos ReefBeat
   - Obtém o SSID do Wi-Fi e os endereços MAC dos seus dispositivos
   - Deteta automaticamente o modelo da sua Raspberry Pi
   - Calcula os níveis de SoC a partir de uma **autonomia pretendida** (12 h, 24 h…)
   - Configura a bateria, a monitorização INA226 + Victron opcional e o MQTT
5. Instala e ativa o serviço systemd
6. Opcionalmente, arranca o serviço de imediato

## 🔄 Gestão do serviço

O instalador cria um serviço systemd chamado `reefbeat-energy-backup`:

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

Para reconfigurar em qualquer altura:

```bash
python3 ~/scripts/reefbeatEnergyBackup/configure.py
sudo systemctl restart reefbeat-energy-backup
```

---

## 🔧 Níveis de montagem do hardware

O sistema constrói-se em três níveis, cada um acrescentando funcionalidades. Pode começar pelo nível 1 e ir evoluindo.

### Nível 1 — Montagem básica

<p align="center">
  <img src="docs/images/level1.png" alt="level1">
</p>

> **Objetivo**: alimentar as bombas a bateria durante os cortes de energia, sem monitorização nem automatização.

#### 📦 Hardware

| Componente | Modelo sugerido | Preço aprox. |
|---|---|---|
| ![Battery](docs/images/batterie.png) **Bateria LiFePO₄ 24V 60Ah** *(carregador 24V/5A incluído)* | [Kepworth 24V 60Ah](https://www.amazon.fr/dp/B0F3X3LB9K) | ~260 € |
| ![Jack connector](docs/images/jack.png) **Adaptador jack para ReefWave** | Conector jack de 5,5 × 2,1 mm para fios soltos | ~5 € |
| ![RSRun connector](docs/images/rsrun.png) **Conector IP68 de 4 pinos para ReefRun/Skimmer** | [Conector IP68 de 4 polos](https://fr.aliexpress.com/item/1005009386771716.html) | ~5 € |
| Cablagem (cabo vermelho/preto de 2,5 mm², terminais, manga termorretrátil, fusível de 15A) | — | ~20 € |

**Orçamento do nível 1: ~290 €**

> 🔊 **Nota sobre o ruído**: o carregador incluído com a bateria Kepworth tem uma ventoinha de arrefecimento ativo relativamente ruidosa. Se pretende instalá-lo perto de uma zona de estar, coloque-o mais longe (lavandaria, garagem) ou passe diretamente ao [nível 3](#nível-3--montagem-avançada) com o carregador Victron Blue Smart, muito mais silencioso (arrefecimento passivo com pouca carga).

#### 🔌 Esquema de ligações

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

#### 📝 Como funciona

O princípio: **a bateria está em série entre o carregador e as cargas**. O carregador (incluído com a bateria Kepworth) mantém-na permanentemente carregada em modo de flutuação, e a bateria alimenta automaticamente quando a rede falha — sem comutador nem eletrónica intermédia.

- **ReefWave**: usam o conector **jack de 5,5 × 2,1 mm** (positivo ao centro)
- **ReefRun e DC Skimmer**: usam o **conector estanque IP68 de 4 pinos** (a bomba tem o seu próprio regulador, os 24V não regulados servem)
- O carregador incluído fica sempre ligado: passa automaticamente a flutuação quando a carga está completa

#### 🔌 Guia de fabrico dos cabos

##### ReefWave — jack de 5,5 × 2,1 mm

<p align="center">
  <img src="docs/images/jack-polarity.png" alt="Jack polarity +24V center" width="200">
</p>

| Pino | Ligação |
|------|---------|
| **Pino central** (interior) | **+24V** |
| **Manga exterior** | **GND (−)** |

Polaridade padrão com positivo ao centro. Solde ou crave um fio vermelho de 2,5 mm² no pino central e um fio preto na manga.

##### ReefRun / DC Skimmer — conector IP68 de 4 pinos

<p align="center">
  <img src="docs/images/rsrun-pinout.png" alt="IP68 4-pin connector pinout" width="300">
</p>

| Pino | Cor | Ligação |
|------|-----|---------|
| **1** (vermelho) | Vermelho | **+24V** |
| **2** (vermelho) | Vermelho | **+24V** |
| **3** (branco) | Preto | **GND (−)** |
| **4** (branco) | Preto | **GND (−)** |

> ⚠️ **Distinção importante:**
>
> - **DC Skimmer** (um só motor): basta ligar os **pinos 1 e 3** (+24V e GND). Os pinos 2 e 4 podem ficar por ligar.
> - **Bomba de retorno (ReefRun)**: **tem de ligar os 4 pinos** — pinos 1+2 para +24V, pinos 3+4 para GND. A bomba de retorno consome mais corrente e usa os dois pares de pinos para repartir a carga. Ligar apenas 2 pinos pode sobreaquecer o conector.

> 🔴 **CRÍTICO — verifique com um multímetro antes de ligar à bateria!**
>
> 1. Ponha o multímetro em **tensão contínua**
> 2. Toque com as pontas de prova nos pinos 1 (+) e 3 (−) do cabo montado
> 3. Ligue por instantes à bateria
> 4. Verifique que lê **+24V a +28V** (não negativo!)
> 5. Uma polaridade invertida **destruirá** o controlador ReefBeat de imediato
>
> **Verifique duas vezes cada cabo antes da primeira utilização. Não há segunda oportunidade.**

> ⚠️ **Segurança**: é obrigatório um **fusível de 15A** no polo + da bateria, logo a seguir à bateria. Este valor corresponde à capacidade do cabo de 2,5 mm² (~16A máx.) e deixa uma margem confortável face ao consumo de pico típico de ~9A (2× ReefWave 45 + ReefRun 12000 + Skimmer + Pi). Em caso de curto-circuito do lado das cargas, é o que salva a bateria (e a sua casa).

> 🔧 **Problema do sensor de copo cheio do DC Skimmer**: alimentado pela bateria LiFePO₄ (26-27V em vez dos 24V originais), o **sensor de copo cheio do escumador deixa de ser fiável** — dispara falsos alarmes de «copo cheio» mesmo depois de recalibrado. É uma limitação de hardware da sonda a tensão mais alta.
>
> **Solução recomendada**: acrescente um [conversor buck DC-DC LM2596](https://www.amazon.fr/dp/B0FLYNNNW) (~2€) entre o barramento da bateria e apenas o escumador, regulado para 24,0V de saída.
>
> <p align="center">
>   <img src="docs/images/lm2596.png" alt="LM2596 DC-DC buck converter" width="200">
> </p>
>
> Ligue-o ao conector IP68 do escumador (apenas pinos 1+3). Depois recalibre o sensor do copo com a aplicação ReefBeat, a integração [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component) ou o [ha-reef-card](https://github.com/Elwinmage/ha-reef-card). A ReefWave e a ReefRun continuam ligadas diretamente à bateria — funcionam bem a 26-27V.

#### ✅ O que obtém

- Continuidade da alimentação durante os cortes (autonomia de ~6-12 h conforme as bombas)
- Nenhuma intervenção necessária quando a luz falha
- Sem monitorização nem redução: as bombas funcionam a 100 % até a bateria se esgotar

#### ❌ Limitações

- Nenhuma visibilidade sobre o estado da bateria
- Sem gestão da redução: a bateria esgota-se depressa e tudo se desliga de uma vez
- Risco de descargas profundas repetidas → envelhecimento acelerado

---

### Nível 2 — Montagem normal *(recomendada)*


<p align="center">
  <img src="docs/images/level2.png" alt="level2">
</p>

> **Objetivo**: acrescentar a monitorização da bateria em tempo real, a deteção automática de cortes e a redução progressiva das bombas em função do SoC. É o nível **recomendado** para uma instalação permanente.

#### 📦 Hardware adicional (além do nível 1)

| Componente | Modelo sugerido | Preço aprox. |
|---|---|---|
| ![INA226](docs/images/ina226.png) **Módulo INA226 0-36V/20A** (shunt de 2 mΩ integrado) | [Fasizi INA226 20A](https://www.amazon.fr/dp/B0B7MYYT2V) | ~14 € |
| ![Pi](docs/images/rpi.png) **Raspberry Pi 3 B+** (ou mais recente) | [Pi 3 B+ 1GB na Kubii](https://www.kubii.com/fr/cartes-nano-ordinateurs/2119-raspberry-pi-3-modele-b-1-gb-kubii-5056561800318.html) | ~40 € |
| microSD de 16 GB classe 10 + alimentação USB para a Pi | — | ~15 € |
| Conversor DC-DC 24V → 5V 3A para a Pi | Regulador buck | ~8 € |
| ![Finder](docs/images/finder.png) **Relé Finder 40.61.8.230.4000** (bobina de 230V, 1 NA/NF) | [Finder 40.61](https://www.amazon.fr/dp/B003A611AE) | ~12 € |
| ![Support](docs/images/support.png) **Base DIN Finder 95.95.3** | [Finder 95.95.3](https://www.amazon.fr/dp/B0018L99AC) | ~8 € |
| Calha DIN de 35 mm (10 cm) + pequena caixa elétrica | — | ~15 € |

**Orçamento adicional: ~112 €** — **Orçamento acumulado do nível 2: ~402 €**

#### 🔌 Esquema de ligações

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

#### 📝 Pormenores das ligações

**Ligação do shunt INA226** (o mais importante):

O módulo INA226 tem de ficar **em série no polo + da bateria**, entre a bateria e todas as cargas. É isso que lhe permite medir a corrente líquida que entra e sai.

```
Battery (+) ──► [IN+ shunt INA226 IN−] ──► Bus + 24V ─┬─► Charger (output)
                                                        ├─► DC-DC to Pi
                                                        ├─► ReefRun
                                                        ├─► ReefWave
                                                        └─► DC Skimmer

Battery (−) ──────────────────────────► Bus − (common)
```

O shunt vê:
- **corrente positiva** = a bateria descarrega (alimenta as cargas)
- **corrente negativa** = a bateria carrega (a partir do carregador)

**Ligação do relé de deteção de cortes**:

O Finder 40.61.8.230 é um **detetor de ausência de tensão da rede**: a sua bobina é alimentada a 230V e os seus contactos NA/NF comutam quando a rede falha.

| Terminal da base 95.95.3 | Ligação |
|---|---|
| A1 | Fase 230V |
| A2 | Neutro 230V |
| 11 (comum) | GND da Pi (Pin 39) |
| 12 (NF) | Pin 37 da Pi (GPIO 26, com pull-up interno) |

Rede presente → bobina excitada → contacto NF aberto → o GPIO lê 1 (puxado para 3,3V).
Corte → a bobina desexcita → o contacto NF fecha → GPIO puxado para GND, lê 0.

**Ligações Pi → INA226** (4 fios):

| GPIO da Pi | INA226 |
|---|---|
| Pin 1 (3.3V) | VCC |
| Pin 6 (GND) | GND |
| Pin 3 (GPIO 2 SDA) | SDA |
| Pin 5 (GPIO 3 SCL) | SCL |

#### ✅ O que obtém

- **Monitorização em tempo real**: tensão, corrente e potência da bateria, SoC por contagem de coulombs
- **Deteção de cortes em < 1 segundo** graças ao relé
- **Redução automática**: as ReefWave descem para 70 %, depois 50 %, depois 10 % à medida que o SoC baixa; o escumador desliga-se em modo de sobrevivência; etc.
- **Instantâneos da configuração**: no momento do corte, a configuração original das bombas é guardada em disco; quando a energia volta, é reposta tal e qual
- **Buffer MQTT**: enquanto o HA está em baixo (quase sempre, num corte real), as medições são guardadas localmente e reenviadas quando o broker regressa → obtém a **curva de descarga completa** no HA
- **Failover de rede**: se o router Wi-Fi também cair, a Pi passa a modo hotspot para continuar acessível

---

### Nível 3 — Montagem avançada

<p align="center">
  <img src="docs/images/level3.png" alt="level3">
</p>

> **Objetivo**: acrescentar a monitorização remota do carregador, um disjuntor conectado para **testes de descarga programados** e um recurso 4G LTE para as notificações quando todas as redes estão em baixo.
>
> Os três acrescentos deste nível são **independentes** — pode instalar qualquer combinação:

| Acrescento | Finalidade | Pode ser instalado sozinho? |
|---|---|---|
| 🔌 **Carregador Victron BLE** | Carregador silencioso + estado do carregador no HA | ✅ Sim |
| ⚡ **Disjuntor conectado** | Testes de descarga automatizados a partir do HA | ✅ Sim |
| 📶 **Módulo 4G LTE** | Notificações + acesso à cloud ReefBeat quando o Wi-Fi está em baixo | ✅ Sim |

#### 📦 Hardware adicional (além do nível 2)

| Componente | Modelo sugerido | Preço aprox. |
|---|---|---|
| ![Charger BLE](docs/images/chargeur.png) **Victron Blue Smart IP22 24/12** *(substitui o carregador Kepworth — silencioso + BLE)* | [Victron Blue Smart IP22 24/12](https://www.amazon.fr/dp/B08P4Z8NL6) | ~155 € |
| ![Circuit breaker](docs/images/disjoncteur.png) **Disjuntor Wi-Fi conectado de 16A com contador** | [Tongou TO-Q-SY1-JWT](https://www.amazon.fr/dp/B08ND2RGX8) | ~30 € |
| ![SIM7600G-H](docs/images/sim7600g-h.png) **HAT 4G SIM7600G-H** *(recomendado — integrado na Pi, RNDIS)* | [Kubii SIM7600G-H HAT](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) | ~75 € |
| ![DC-DC 5V](docs/images/dcdc-5v.png) **Módulo DC-DC 24V→5V 5A** *(necessário com o HAT SIM7600 — a USB da bateria sozinha não consegue alimentar os dois)* | [DC-DC Buck 9-36V to 5.2V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) | ~2.50 € |

*Ou, em alternativa ao SIM7600:*

| Componente | Modelo sugerido | Preço aprox. |
|---|---|---|
| ![Huawei E3372h](docs/images/huawei-e3372h-320.png) **Pen USB 4G Huawei E3372h-320** *(ligar e usar, sem alimentação adicional)* | [Huawei E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) | ~40 € |
| **Partilha de ligação por USB a partir de um smartphone** *(sem hardware adicional, telemóvel alimentado pela USB da RPi)* | — | 0 € |

**Orçamento adicional máximo: ~262 €** (os três com SIM7600) — **Orçamento acumulado do nível 3: ~664 €**

#### 🔌 Esquema de ligações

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

#### 📝 Pormenores

**Disjuntor Tongou TO-Q-SY1-JWT**:

Um disjuntor modular para calha DIN controlado por Wi-Fi (protocolo Tuya, integrável no HA através do [Local Tuya](https://github.com/rospogrigio/localtuya) ou da integração oficial Tuya Cloud). Fornece ainda medições em tempo real de kWh / V / A — úteis para verificar que o carregador passa a bateria quando se simula um corte.

**Ligações**: o disjuntor é instalado **imediatamente a montante** do carregador Victron e do relé Finder. Quando o desliga a partir do HA, é exatamente como um corte de energia real:

- O carregador deixa de fornecer energia
- O relé Finder vê a ausência de tensão → o contacto comuta
- A Pi vê o corte pelo GPIO e desencadeia de imediato a redução

**Carregador Victron Blue Smart IP22 24/12 (com BLE)**:

Substitui o carregador Kepworth fornecido com a bateria. Além de acrescentar Bluetooth Low Energy, **é nitidamente mais silencioso**: arrefecimento passivo com pouca carga, a ventoinha só arranca em plena carga acima de 8A. Ideal se o sistema estiver instalado numa zona de estar.

Publica no HA:
- Estado do carregador (`storage` / `bulk` / `absorption` / `float`)
- Tensão e corrente de saída em tempo real
- Códigos de erro (sobreaquecimento, tensão da bateria fora do intervalo…)

Configuração: obtenha a **chave de cifra** na aplicação VictronConnect (Settings → Product Info → Instant Readout → «Show») e introduza-a no assistente de configuração.

**HAT 4G SIM7600G-H** *(recomendado)*:

<p align="center">
  <img src="docs/images/sim7600g-h.png" alt="SIM7600G-H 4G HAT" width="300">
</p>

O [HAT SIM7600G-H](https://www.kubii.com/fr/hat-cartes-d-extensions/3296-module-hat-lte-cat-4-4g-3g-2g-pour-raspberry-pi-3272496306189.html) (~75€) liga-se à Raspberry Pi por USB. LTE Cat4 a 150 Mbps, bandas globais, com posicionamento GNSS.

O assistente configura-o automaticamente em **modo RNDIS** — o módulo aparece como uma interface de rede USB (`usb0`) com DHCP. Depois da configuração inicial, não são precisos PPP, QMI nem comandos AT para os dados.

**Primeira configuração** (feita pelo assistente):
1. Configurar o APN: `AT+CGDCONT=1,"IP","your_apn"`
2. Mudar para RNDIS: `AT+CUSBPIDSWITCH=9011,1,1`
3. O módulo reinicia → aparece `usb0` com IP por DHCP

Depois da configuração inicial, o módulo arranca automaticamente em modo RNDIS em cada arranque da RPi — de forma totalmente autónoma.

> ⚡ **Nota sobre a alimentação**: a porta USB integrada da bateria consegue alimentar a Pi sozinha (~2,1A), mas **não a Pi e o HAT SIM7600 em simultâneo**. Com o SIM7600, alimente a RPi por USB através de um [módulo buck DC-DC 24V→5V 5A](https://www.amazon.fr/dp/B0F9FLF6QB) (~2.50€) ligado ao barramento de +24V da bateria.

**Teste:** `python3 test_sim7600.py` executa um diagnóstico completo (série, SIM, sinal, rede, conectividade).

**Monitorização LTE**: a cada 10 minutos (configurável), o sistema interroga o modem por comandos AT e publica no HA: intensidade do sinal (dBm), qualidade do sinal, operador, tipo de rede (4G/3G/2G), estado do SIM, modelo do modem, firmware, IMEI, IP e estado da conectividade.

##### Alternativa Huawei E3372h-320

<p align="center">
  <img src="docs/images/huawei-e3372h-320.png" alt="Huawei E3372h-320" width="300">
</p>

O [E3372h-320](https://www.amazon.fr/HUAWEI-51071SMK-Huawei-E3372h-320-LTE-Stick/dp/B085RDTZMP) (~40€) é uma solução mais simples, de ligar e usar. Basta ligá-lo à porta USB da Pi com um cartão SIM ativo — cria uma interface Ethernet virtual (`eth1`), sem configuração. Interface web HiLink em `http://192.168.8.1`.

> 🔑 **PIN do SIM**: durante a configuração, o assistente deteta se o SIM exige um PIN, introdu-lo e propõe **desativá-lo de forma permanente**. Fortemente recomendado — caso contrário, o modem não consegue voltar a ligar-se depois de um ciclo de alimentação.

##### Alternativa com partilha de ligação por USB

Se não quiser comprar um modem, pode usar um **smartphone ligado por USB** como modem 4G/5G. Ative a partilha de ligação por USB no telemóvel (Definições → Rede → Hotspot → Partilha por USB), ligue-o à RPi e o assistente deteta-o. O telemóvel é alimentado por USB pela RPi (que está a bateria), pelo que se mantém carregado durante o corte.

**Gateway de internet 4G para os dispositivos ReefBeat** *(as três opções LTE)*: quando o hotspot da RPi está ativo, a RPi funciona como router NAT — reencaminha por 4G o tráfego de internet dos dispositivos ReefBeat (ligados ao hotspot). A **aplicação móvel Red Sea continua a funcionar** durante um corte de energia.

#### ✅ O que obtém

- **Controlo remoto da rede elétrica** que alimenta a bateria, a partir do HA
- **Testes de descarga programados**: ver a [secção do blueprint](#-blueprint-de-teste-automático-da-bateria)
- **Visibilidade total sobre o carregador** (modo, corrente, erros)
- **Medição do consumo total** em kWh através do disjuntor Tongou
- **Notificações mesmo quando tudo está em baixo** graças ao 4G LTE
- **A aplicação móvel Red Sea continua a funcionar** durante os cortes (gateway 4G)
- **Telemetria LTE no HA** — sinal, operador, tipo de rede, estado do SIM, IMEI

---

### Aumentar a autonomia

<p align="center">
  <img src="docs/images/level3_upgraded.png" alt="level3_upgraded">
</p>

> **Objetivo**: duplicar (ou mais) a capacidade da bateria para cortes mais longos.

O método mais simples e mais seguro é acrescentar uma ou mais **baterias idênticas em paralelo**. As baterias LiFePO₄ com BMS interno (como a Kepworth 24V 60Ah) suportam nativamente o funcionamento em paralelo.

#### 📦 Hardware por bateria adicional

| Componente | Preço aprox. |
|---|---|
| 1× bateria LiFePO₄ 24V 60Ah idêntica | ~260 € |
| 2× cabos de interligação de 2,5 mm² (50 cm vermelho + 50 cm preto, cravados) | ~10 € |
| 1× **fusível de 15A** em linha (um por bateria adicional) | ~3 € |

**Orçamento por cada +60 Ah: ~273 €**

#### 🔌 Esquema de ligações em paralelo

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

#### 📝 Regras importantes

1. **Apenas baterias idênticas**: mesma marca, mesmo modelo, idealmente a mesma idade. Misturar baterias de capacidades ou idades diferentes sobrecarrega a mais fraca → envelhecimento acelerado.
2. **Equilíbrio inicial**: antes de as ligar em paralelo, carregue cada bateria separadamente a 100 % e verifique que estão à mesma tensão (±0,1V). Caso contrário, a igualização faz-se com uma corrente elevada entre baterias → risco de fundir os terminais.
3. **Cabos com a mesma secção**: se uma bateria tiver um cabo mais comprido ou mais fino, descarrega menos → desequilíbrio permanente.
4. **Um fusível por bateria**, e não um único fusível comum: se uma bateria falhar, só essa fica isolada.
5. **Sem alterações no shunt INA226**: continua no barramento comum e vê a corrente **total** das duas baterias — exatamente o que se pretende para o SoC.

#### 📊 Capacidades acumuladas e autonomias estimadas

Para uma instalação típica (2× ReefWave 45 + 1× ReefRun 12000 + DC Skimmer + Pi):

| Configuração | Capacidade útil | Autonomia pretendida de 24 h |
|---|---|---|
| 1× 60 Ah | 1228 Wh | alcançável (32 h estimadas) |
| 2× 60 Ah | 2457 Wh | confortável (mais de 60 h estimadas) |
| 3× 60 Ah | 3686 Wh | de luxo (mais de 90 h) |

> ⚠️ Volte a executar o assistente `configure.py` depois de acrescentar uma bateria, para atualizar a capacidade total em `config.json`. O cálculo dos cenários passa a tê-la em conta automaticamente.

---

## ⚙️ Configuração

O assistente `configure.py` é interativo e bilingue (FR/EN conforme o idioma do sistema). Conduz por vários passos:

1. **Rede** — confirmação do SSID do Wi-Fi (lido do NetworkManager)
2. **Deteção dos dispositivos ReefBeat** — procura automática na sub-rede, seleção dos dispositivos a proteger
3. **Deteção de cortes** — GPIO do relé (recomendado) ou monitorização da corrente
4. **Bateria** — capacidade do conjunto (Ah)
5. **Monitorização** — INA226 (obrigatório, detetado automaticamente no I2C) + Victron BLE (opcional)
6. **Modo de reserva** — à escolha entre:
   - **Auto** (recomendado): define uma autonomia pretendida, o assistente deteta a Pi, pergunta pelas cargas auxiliares e calcula os níveis de SoC e as intensidades ótimos
   - **Simples**: uma única velocidade de reserva para tudo
7. **MQTT** — parâmetros de ligação ao Home Assistant
8. **Notificações push** — tópico ntfy.sh + recurso 4G LTE (E3372h ou partilha de ligação) + gateway NAT
   Depois, a **vigilância do modo Poseidon**, opcional
9. **Reinício programado** — reinício automático da RPi por cron (ignorado se estiver a bateria)
10. **Intervalo de sondagem**

O resultado é guardado em `config.json` e pode ser editado à mão se necessário.

---

## 🏠 Home Assistant

### Sensores publicados automaticamente

Todos os sensores aparecem automaticamente no HA assim que as configurações de descoberta MQTT são publicadas.

| Sensor | Descrição |
|---|---|
| `sensor.reef_battery_voltage` | Tensão da bateria (V) |
| `sensor.reef_battery_current` | Corrente (A, + = descarga) |
| `sensor.reef_battery_power` | Potência (W) |
| `sensor.reef_battery_soc` | Estado de carga (%) |
| `sensor.reef_battery_power_state` | mains / battery |
| `sensor.reef_battery_pump_intensity` | Intensidade média das bombas (%) |
| `sensor.reef_battery_runtime` | Autonomia estimada (h) — mostra sempre «se a energia falhasse agora» |
| `sensor.reef_battery_outage_duration` | Duração do corte em curso (min) |
| `sensor.reef_battery_network_mode` | client / rejoin / hotspot |
| `sensor.reef_battery_monitor_source` | ina226 |

**Se o Victron BLE estiver configurado** (nível 3):

| Sensor | Descrição |
|---|---|
| `sensor.reef_battery_charger_voltage` | Tensão de saída do carregador (V) |
| `sensor.reef_battery_charger_current` | Corrente de saída do carregador (A) |
| `sensor.reef_battery_charger_state` | bulk / absorption / float / storage |
| `sensor.reef_battery_charger_error` | no_error / … |
| `sensor.reef_battery_charger_power` | Potência de saída do carregador (W) |

**Marcadores estáveis.** Cada sensor de medição acima tem um atributo `reef_role` (`battery_power`, `battery_soc`, `power_state`, `runtime`, `charger_power`…): o [ha-reef-card](https://github.com/Elwinmage/ha-reef-card) e o blueprint de teste da bateria encontram as entidades através dele, pelo que mudar o nome de uma entidade no Home Assistant não estraga nada. O sensor de intensidade das bombas tem ainda um atributo `controllers` que lista as bombas comandadas por este serviço (nome do dispositivo, id de hardware e canal de uma bomba ReefRun): o cartão mostra essas bombas na sua vista de fluxos de energia e acompanha a lista depois de `configure.py` ser executado de novo e de o serviço ser reiniciado.

**Se o 4G LTE estiver configurado** (nível 3):

| Sensor | Descrição |
|---|---|
| `sensor.reef_battery_lte_signal` | Intensidade do sinal (dBm) |
| `sensor.reef_battery_lte_signal_quality` | Qualidade do sinal (escala RSSI 0-31) |
| `sensor.reef_battery_lte_operator` | Nome do operador (p. ex. Orange F) |
| `sensor.reef_battery_lte_network_type` | Tipo de rede (LTE/HSPA+/EDGE/GSM) |
| `sensor.reef_battery_lte_sim_status` | Estado do SIM (ready/pin_required/absent) |
| `sensor.reef_battery_lte_connected` | Internet acessível por 4G (ON/OFF) |
| `sensor.reef_battery_lte_ip` | Endereço IP da interface LTE |
| `sensor.reef_battery_lte_model` | Modelo do modem |
| `sensor.reef_battery_lte_manufacturer` | Fabricante do modem |
| `sensor.reef_battery_lte_firmware` | Versão de firmware do modem |
| `sensor.reef_battery_lte_imei` | IMEI do modem |

Os sensores LTE são atualizados a cada 10 minutos (configurável através de `lte_monitor.check_interval_min` em `config.json`).

### Buffer MQTT

Durante um corte, o HA e o broker MQTT estão quase sempre indisponíveis (dependem da mesma rede elétrica). O serviço escreve todas as medições em `/var/lib/reefbeat-energy-backup/mqtt/messages.jsonl` e reenvia-as automaticamente quando o broker regressa → obtém a curva completa a posteriori, sem falhas.

Configuração opcional em `config.json`:

```json
"mqtt": {
  "buffer_dir": "/var/lib/reefbeat-energy-backup/mqtt",
  "buffer_retention_days": 7
}
```

---

## 🔀 Failover de rede — fluxo completo

Quando é detetado um corte de energia e o router de casa cai, a sequência completa é esta:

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

## 📱 Notificações push (ntfy.sh)

Receba os alertas diretamente no telemóvel, sem o Home Assistant, com o serviço gratuito [ntfy.sh](https://ntfy.sh).

**Colocação em serviço:**
1. Instale a aplicação ntfy ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [iOS](https://apps.apple.com/app/ntfy/id1625396347))
2. Subscreva o seu tópico (configurado durante o assistente)
3. É tudo — as notificações são enviadas automaticamente quando a energia falha

**Eventos notificados** (apenas durante os cortes):
- ⚡ Corte de energia detetado (com SoC e autonomia estimada)
- ✅ Energia restabelecida (com a duração do corte)
- 🟡🟠🔴 Mudanças de nível das bombas (eco → sobrevivência → crítico)
- 🚨 Bateria em nível crítico (alertas repetidos a cada 60 s)
- 📡 Estado do failover de rede

**Prioridades:** corte = `high` (som), crítico = `urgent` (alarme persistente), informação = `default` (silencioso)

**Teste a partir da linha de comandos:**

```bash
python3 test_notif.py                     # Simple test
python3 test_notif.py --type outage       # Simulate power outage
python3 test_notif.py --type critical     # Simulate critical battery (alarm)
python3 test_notif.py --type restored     # Simulate power restored
python3 test_notif.py --lte              # Force send via 4G modem
python3 test_notif.py --message "Hello"   # Custom message
```

---

## 🔱 Vigilância do modo Poseidon

O [modo Poseidon](https://github.com/Elwinmage/ha-reefbeat-component/blob/main/doc/pt/poseidon.pt.md#modo-poseidon) aponta os seus dispositivos ReefBeat para um relay MQTT dentro do Home Assistant. Se esse relay falhar, os dispositivos perdem a cloud Red Sea. Este serviço observa o relay de fora e devolve os dispositivos ao broker Red Sea.

| Situação | O que faz |
|---|---|
| O relay responde e pelo menos um dispositivo troca dados com a Red Sea | Nada: mantém atualizada a lista dos dispositivos e das suas chaves |
| Nada em modo Poseidon | Nada |
| Sem resposta, ou sem qualquer tráfego | Notifica e volta a verificar depois de `retry_delay_min` |
| Continua a falhar, broker Red Sea acessível | **Todos** os dispositivos voltam ao modo normal, e depois uma notificação que os enumera |
| Continua a falhar, broker Red Sea inacessível | Nada, os dispositivos ficam intocados: não há Internet |
| O hotspot está prestes a arrancar | Antes, todos os dispositivos voltam ao modo normal, sem qualquer verificação: no hotspot não conseguem chegar ao relay. As verificações ficam em pausa até o hotspot parar |

Um dispositivo em manutenção nunca faz comutar os outros: basta que um dispositivo fale. No pior dos casos, os dispositivos estão de volta cerca de 20 minutos depois de uma falha, o que deixa margem para um reinício do Home Assistant. A vigilância nunca ativa o modo Poseidon: isso volta a fazê-lo a partir do Home Assistant, depois de reparado.

### Colocação em serviço

`python3 configure.py` pergunta por isso, ou edite `config.json`:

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

`port` e `key` vêm de *Poseidon > Configurar > Definições do Poseidon* no Home Assistant. Teste-os com:

```bash
python3 poseidon_watchdog.py --config config.json status
```

Depois reinicie o serviço. A cache contém as chaves dos seus dispositivos, pelo que é escrita legível apenas pelo seu dono. `config.json` contém a chave da vigilância: mantenha-o privado.

> [!NOTE]
> Uma instalação atualizada a partir de uma versão anterior precisa do pacote `cryptography`: `pip3 install --break-system-packages cryptography`. Sem ele, a vigilância fica desligada e o registo indica-o.

> [!NOTE]
> Só os dispositivos da reserva se podem juntar ao hotspot (lista branca de MAC). Um dispositivo em modo Poseidon que esteja inacessível antes de este arrancar, e que não esteja na sua lista de reserva, fica no relay até a rede de casa regressar; a notificação nomeia-o.

Para vigiar o relay sem o hardware de reserva de energia, execute o módulo sozinho em qualquer máquina com Python e `cryptography`: `python3 poseidon_watchdog.py --config config.json run`.

---

## 🤖 Blueprint de teste automático da bateria

> **Disponível apenas com o nível 3** (requer o disjuntor Tongou).

Este blueprint do Home Assistant desencadeia periodicamente um **teste de descarga real**: corta o disjuntor da rede durante 40 minutos, observa a curva de descarga e compara-a com a previsão calculada pelo cenário.

### Como funciona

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

### Instalação do blueprint

1. No Home Assistant, vá a **Configuração → Automatizações & cenários → Blueprints**
2. Clique em **Importar blueprint** (em baixo à direita)
3. Cole este URL:
   ```
   https://raw.githubusercontent.com/Elwinmage/reefbeatEnergyBackup/refs/heads/main/blueprints/reef_battery_test.yaml
   ```
4. Clique em **Pré-visualizar** e depois em **Importar blueprint**
5. Vá a **Automatizações → Criar automatização → Criar a partir de um blueprint**
6. Selecione **reefbeat⚡Backup — Battery Test**
7. Preencha: agendamento, pessoa, serviço de notificação, interruptor do disjuntor, sensores de SoC/tensão/potência, capacidade da bateria, duração do teste, tolerância, limiar de tensão de emergência

### Precauções importantes

⚠️ **Nunca lance um teste sem ninguém em casa**: se a bateria estiver em mau estado ou o cenário mal calibrado, o teste pode levar à paragem total das bombas para lá dos 40 minutos. Uma pessoa tem de poder intervir manualmente.

⚠️ **Primeira utilização**: faça primeiro um teste **manual** (baixe o disjuntor à mão durante 5-10 min) para verificar que todo o sistema reage corretamente, antes de programar testes automáticos de 40 min.

⚠️ **Horário**: evite as horas de alimentação dos peixes e dos corais. Escolha um período calmo.

---

## 📁 Estrutura do projeto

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

## 🔧 Ferramentas de linha de comandos

| Comando | Descrição |
|---------|-----------|
| `python3 configure.py` | Reconfigurar (voltar a executar o assistente) |
| `python3 test_reefbeat.py` | Testar a comunicação com os dispositivos ReefBeat |
| `python3 test_reefbeat.py --read` | Ler o estado atual de todos os dispositivos |
| `python3 test_reefbeat.py --test-all` | Ciclo de teste completo (ler → alterar → verificar → repor) |
| `python3 test_sim7600.py` | Testar o módulo 4G SIM7600G-H (série, SIM, sinal, conectividade) |
| `python3 test_notif.py` | Testar as notificações push |
| `python3 update.py` | Procurar atualizações |
| `python3 update.py --install` | Instalar a atualização disponível |
| `python3 ble_scan.py` | Procurar dispositivos Victron BLE |
| `python3 setup.py --check` | Verificar as dependências e o hardware |

---

## ⏰ Reinício programado

O assistente pode programar um reinício automático da RPi por cron para prevenir problemas de estabilidade a longo prazo (fugas de memória, processos zombie). O reinício é **ignorado automaticamente se o sistema estiver a bateria** — verifica o GPIO do relé antes de reiniciar.

Exemplo de configuração (através do assistente):
- Intervalo: todos os dias (configurável de 1 a 30 dias)
- Hora: 01:00 (qualquer HH:MM)
- Tarefa cron: `/etc/cron.d/reefbeat-reboot`
- Script de verificação: `/usr/local/bin/reefbeat-reboot-check.sh`

Para o desativar manualmente:

```bash
sudo rm /etc/cron.d/reefbeat-reboot
```

---

## 🔄 Atualizações

### A partir do Home Assistant

Uma entidade `update` aparece automaticamente no HA (`update.reef_battery_update`). Mostra a versão atual e a mais recente, com um botão **Instalar** quando há uma atualização disponível — tal como qualquer add-on do HA.

O serviço consulta o GitHub a cada 6 horas (configurável). Depois de clicar em «Instalar», a atualização é descarregada, é feita uma cópia de segurança de config.json e o serviço reinicia automaticamente.

### A partir da linha de comandos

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

## 🔌 Power Flow Card Plus (painel opcional)

> [!TIP]
> O [ha-reef-card](https://github.com/Elwinmage/ha-reef-card/blob/main/doc/pt/energybackup.pt.md#energia-de-reserva) desenha esta vista sozinho: sem YAML, sem sensor de modelo. A configuração manual que se segue só é útil para um painel personalizado.

<p align="center">
  <img src="docs/images/power-flow-card.png" alt="Powerflow Card center">
</p>

Pode visualizar os fluxos de energia do sistema de bateria num painel do Home Assistant com o [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) (*Configuração > Marketplace*).

O cartão mostra em tempo real os fluxos de energia entre a rede (mains), a bateria e cada bomba (bombas de circulação ReefWave, bomba de retorno ReefRun, DC Skimmer), com ícones dinâmicos que mudam conforme o estado da bomba.

> 💡 **Com o [ha-reef-card](https://github.com/Elwinmage/ha-reef-card), nada do que se segue tem de ser escrito à mão.** Escolha o dispositivo `Reef Battery Backup` no cartão: ele encontra os sensores do serviço e as suas bombas e configura o Power Flow Card Plus sozinho (o Power Flow Card Plus tem, ainda assim, de estar instalado; o cartão dá-lhe a ligação quando falta). A configuração manual que se segue é para um painel sem ha-reef-card.

#### Sensores de modelo para os nós das bombas

Acrescente estes sensores de modelo ao seu `configuration.yaml` para agregar as velocidades das bombas para o Power Flow Card. Adapte os IDs das entidades aos seus dispositivos:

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

#### Ícones dinâmicos através do `config-template-card`

O `power-flow-card-plus` só suporta um ícone estático por nó `individual` ([discussão n.º 355](https://github.com/flixlix/power-flow-card-plus/discussions/355)). Para mudar os ícones conforme o estado da bomba (`redsea:gyre-off/min/med/max`, `redsea:pump-on/off`, `redsea:skimmer-on/off`), envolva o cartão com o [`config-template-card`](https://github.com/iantrich/config-template-card) (*Configuração > Marketplace*): o invólucro reavalia as variáveis `${...}` sempre que uma entidade listada muda de estado e passa a configuração final ao cartão filho.

Exemplo completo e funcional (adapte os IDs das entidades aos seus dispositivos):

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

Notas sobre os valores:

- **Bateria**: `sensor.reef_battery_backup_puissance` é positivo enquanto a bateria descarrega, que é o que o Power Flow Card Plus espera de uma entidade de bateria única. **Não** defina `invert_state: true`: a carga e a descarga ficariam trocadas e o nó do aquário ficaria em 0 W durante um corte.
- **Rede**: a entidade `grid` tem de ser uma potência em W. `sensor.reef_battery_backup_puissance_chargeur` só existe com um carregador Victron (nível 3); sem ele, omita o bloco `grid`. O carregador alimenta tanto a bateria como as bombas, pelo que o cartão mostra `potência do carregador − carga da bateria` no nó do aquário.
- **Topologia** (Power Flow Card Plus 0.5.0 e posteriores): `topology: battery_hub` corresponde às ligações desta reserva, em que a bateria está no barramento entre o carregador e as bombas (uma UPS em contínua: todas as cargas passam pela bateria). O cartão desenha então rede → bateria → aquário, e nunca um fio rede → aquário que contorne a bateria. As versões anteriores ignoram a opção e desenham a disposição `standard`. Não use `isolated_battery`: remove o fio rede ↔ bateria, que é o que o carregador usa.
- **Aquário**: o valor do nó `home` é calculado pelo cartão. A sua `entity` (o contador de energia consumida) é apenas o que um clique no nó abre.
- **Bombas ReefRun**: as entidades `number` de velocidade são usadas diretamente; não é preciso sensor de modelo para elas.

> 💡 Os ícones `redsea:gyre-*`, `redsea:pump-*` e `redsea:skimmer-*` vêm do pacote de ícones personalizados do [ha-reefbeat-component](https://github.com/Elwinmage/ha-reefbeat-component).

---

## ⚠️ Importante: ReefWave e sincronização com a cloud

> **As ReefWave são «escravas da cloud»** — são os únicos dispositivos ReefBeat comandados pela cloud Red Sea e não localmente.

Quando o reefbeat⚡Backup altera o programa de ondas de uma ReefWave durante um corte (redução da intensidade, passagem a fluxo uniforme), usa a **API HTTP local**, que funciona perfeitamente — o dispositivo muda de comportamento de imediato.

No entanto, **a cloud Red Sea e a aplicação móvel não sabem desta alteração**. A cloud continua a pensar que a ReefWave está a executar a sua programação original. Isto significa:

**Durante um corte:**
- ✅ A ReefWave funciona fisicamente à intensidade reduzida (a API local funciona)
- ✅ O Home Assistant vê o estado correto (lê diretamente do dispositivo)
- ⚠️ A aplicação móvel ReefBeat mostra a programação antiga (lê da cloud)

**Quando a energia volta:**
- ✅ O reefbeat⚡Backup repõe o programa de ondas original a partir do seu instantâneo
- ✅ O dispositivo, o Home Assistant e a aplicação móvel voltam a estar sincronizados
- ✅ Nenhuma intervenção manual necessária

**Na prática**, não é um problema: durante um corte, não se gerem programas de ondas na aplicação. O que importa é que as bombas funcionem fisicamente à intensidade certa e que tudo seja reposto corretamente quando a energia voltar.

> 💡 Esta limitação diz respeito apenas à ReefWave. As ReefRun (bombas de retorno, escumadores) são comandadas localmente e mantêm-se sempre sincronizadas com a aplicação.

---

## 🐛 Resolução de problemas

Problemas comuns:

- `Failed to add edge detection` → instale `python3-rpi-lgpio`
- O INA226 lê `0.000A` → verifique que o shunt está ligado em série
- Victron `'Scanner' has no attribute 'scan'` → versão do `victron-ble` incompatível
- Faltam os sensores da descoberta MQTT → verifique as credenciais e `base_topic`
- `runtime_h` mostra `-1.0` → atualize para a versão mais recente (corrigido)

---

## 📜 Licença

MIT
