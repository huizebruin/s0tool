<div align="center">

# S0tool

![S0tool Logo](./static/assets/s0tool-logo.jpg)

**Monitor your water and energy consumption locally with Home Assistant and ESPHome**

[![Last Commit][github-last-commit]][github-master]
[![GitHub Activity][commits-shield]][commits]
[![License][license-shield]](LICENSE)
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![Contributors][contributors-shield]][contributors-url]
[![GitHub Release](https://img.shields.io/github/release/huizebruin/s0tool.svg)](https://github.com/huizebruin/s0tool/releases)
[![Discord][discord-shield]][discord]

[![Made for ESPHome](https://img.shields.io/badge/Made_for-ESPHome-black?logo=esphome)](https://esphome.io)

[Website](https://s0tool.nl) • [Web Installer](https://s0tool.nl/installation.html) • [DIY or Buy](https://s0tool.nl/diyorbuy.html) • [Translations](https://s0tool.nl/translations.html) • [Troubleshooting](https://s0tool.nl/troubleshooting.html) • [FAQ](https://s0tool.nl/faq.html) • [Shop](https://www.huizebruin.nl/shop) • [Discord](https://discord.gg/AskpfnY)

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Quick Start](#-quick-start)
- [Hardware & Wiring](#-hardware--wiring)
- [Firmware Variants & Translations](#️-firmware-variants--translations)
- [Home Assistant Integration](#-home-assistant-integration)
- [Compatible Meters](#-compatible-meters)
- [Troubleshooting & Support](#-troubleshooting--support)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

The **S0tool** is an open-source, ESPHome-based device that turns traditional water meters and S0 pulse kWh meters into local smart meters for Home Assistant — 100% cloud-free.

| S0tool Device | Home Assistant Dashboard |
|:---:|:---:|
| ![S0tool Device](./static/assets/s0tool-huizebruin.jpg) | ![Dashboard](./static/assets/s0tool-dashboard.png) |

> **📖 Full guides & web installer:** visit **[s0tool.nl](https://s0tool.nl)** for step-by-step installation guides, wiring diagrams and browser flashing.
> **🇳🇱 Nederlandse documentatie:** [Huizebruin.nl](https://www.huizebruin.nl/home-assistant/wat-is-de-s0tool/)

---

## ✨ Features

- 💧 **Water meter monitoring** – real-time water flow (`L/min`) and total consumption (`m³`).
- ⚡ **Energy meter support** – kWh and power via S0 pulse outputs (solar, heat pumps, sub-meters).
- 🏠 **100% local & cloud-free** – native ESPHome API with Home Assistant auto-discovery.
- 📊 **Energy Dashboard ready** – water consumption, water flow and energy tracking.
- 🌐 **Web-based flashing** – install or update firmware from your browser via ESP Web Tools.
- 🔄 **OTA updates** – wireless firmware updates through ESPHome or Home Assistant.

---

## 🚀 Quick Start

### Minimum Requirements

| Requirement | Specification |
|:---|:---|
| **Home Assistant** | 2026.8.0 or newer |
| **ESPHome** | 2026.8.0 or newer |
| **Microcontroller** | Wemos D1 Mini (V1 / V3.0 ESP8266) |
| **Network & Power** | 2.4 GHz Wi-Fi • 5V 1A USB power |

### Flash via Browser (Recommended)

1. Connect your S0tool / Wemos D1 Mini to your computer via USB (see the USB driver table on **[Troubleshooting](https://s0tool.nl/troubleshooting.html#drivers)** if it isn't detected).
2. Open **[s0tool.nl/installation.html](https://s0tool.nl/installation.html)** in Chrome, Edge or Opera.
3. Select your firmware variant, click **Install** and enter your Wi-Fi credentials.
4. Home Assistant detects the device under **Settings → Devices & Services → ESPHome**.

---

## 🛠 Hardware & Wiring

Order a ready-made S0tool from the **[Huizebruin Shop](https://www.huizebruin.nl/shop)** or build your own from off-the-shelf parts — see **[s0tool.nl/diyorbuy.html](https://s0tool.nl/diyorbuy.html)** for the full shopping list and wiring schematics.

- **Wemos D1 Mini (ESP8266)**
- **5V NPN proximity sensor** (`LJ18A3-8-Z/BX-5V` recommended) on `D2`, with a **10KΩ resistor** between `5V` and `D2`
- **2-wire pulse sensor** (alternative, e.g. Cyble Sensor V2 or a reed contact) on `D2` and `GND`, with a **10KΩ resistor** between `5V` and `D2`, same as NPN (ready-made S0tool: already on the board)
- **S0 kWh pulse input**: port 20 on `5V`, port 21 on `D5`, with a **10KΩ resistor** between `GND` and `D5`

| DIY: water + kWh | Ready-made S0tool | DIY: 2-wire sensor (Cyble, reed contact) |
|:---:|:---:|:---:|
| ![DIY wiring](./static/assets/s0tool-wiring-diy-water-kwh.svg) | ![Ready-made wiring](./static/assets/s0tool-wiring-ready-made.svg) | ![2-wire sensor wiring](./static/assets/s0tool-wiring-diy-2-wire.svg) |

---

## ⚙️ Firmware Variants & Translations

The **Standard** (water meter + kWh), the **Watermeter only** and the **kWh Meter only** firmware exist in a Dutch and an English version. Use the Home Assistant files that belong to **your** version — the entity IDs differ, so the files of one version do not work with the other.

| | 🇳🇱 Dutch Standard | 🇬🇧 English Standard |
|:---|:---|:---|
| **Firmware** | `s0tool-standard` | `s0tool-standard-eng` |
| **Entity IDs** | `sensor.actuele_energie`, `sensor.totaal_opgebracht`, `sensor.watermeter_totaal` | `sensor.current_power`, `sensor.total_energy`, `sensor.water_meter_total` |
| **HA package** | [`packages/s0tool_nl.yaml`](packages/s0tool_nl.yaml) | [`packages/s0tool_standard_eng.yaml`](packages/s0tool_standard_eng.yaml) |
| **Utility meters** | [`utility_meter/utility.yaml`](utility_meter/utility.yaml) | [`utility_meter/utility_eng.yaml`](utility_meter/utility_eng.yaml) |
| **Meter reading actions** | `meterstand_water`, `meterstand_kwh` | `meter_reading_water`, `meter_reading_kwh` |

| | 🇳🇱 Dutch Watermeter | 🇬🇧 English Watermeter |
|:---|:---|:---|
| **Firmware** | `s0tool-watermeter` | `s0tool-watermeter-eng` |
| **Entity IDs** | `sensor.watermeter_flow`, `sensor.watermeter_totaal` | `sensor.water_meter_flow`, `sensor.water_meter_total` |
| **HA package** | [`packages/s0tool_nl.yaml`](packages/s0tool_nl.yaml) (water part) | [`packages/s0tool_watermeter_eng.yaml`](packages/s0tool_watermeter_eng.yaml) |
| **Utility meters** | [`utility_meter/utility.yaml`](utility_meter/utility.yaml) (water part) | [`utility_meter/utility_eng.yaml`](utility_meter/utility_eng.yaml) (water part) |
| **Meter reading action** | `meterstand_water` | `meter_reading_water` |

| | 🇳🇱 Dutch kWh Meter | 🇬🇧 English kWh Meter |
|:---|:---|:---|
| **Firmware** | `s0tool-kwh-puls` | `s0tool-kwh-puls-eng` |
| **Entity IDs** | `sensor.actuele_energie`, `sensor.totaal_opgebracht` | `sensor.current_power`, `sensor.total_energy` |
| **HA package** | [`packages/s0tool_nl.yaml`](packages/s0tool_nl.yaml) (kWh part) | [`packages/s0tool_kwh_eng.yaml`](packages/s0tool_kwh_eng.yaml) |
| **Utility meters** | [`utility_meter/utility.yaml`](utility_meter/utility.yaml) (kWh part) | [`utility_meter/utility_eng.yaml`](utility_meter/utility_eng.yaml) (kWh part) |
| **Meter reading action** | `meterstand_kwh` | `meter_reading_kwh` |

- **Entity name translations (NL / EN / DE / FR):** the files in [`s0tool_translations/`](s0tool_translations/) change only the *displayed* names of the Dutch firmware; the IDs stay the same. Setup: **[s0tool.nl/translations.html](https://s0tool.nl/translations.html)**.
- **Other configurations:** the special builds (DSZ12D, LEM022SJ, DSZ15DE, WSZ15D32A, SDM72D, S0 water meter, flow sensor, …) are in [`esphome/`](esphome/) and selectable in the [web installer](https://s0tool.nl/installation.html). These exist in one language only: Dutch, except DSZ15DE + water (`s0tool-dsz15de-water`), which has English entity names.

---

## 🏠 Home Assistant Integration

- **Energy Dashboard, utility meters & packages:** step-by-step setup and copy-paste YAML on **[s0tool.nl/troubleshooting.html](https://s0tool.nl/troubleshooting.html#configuration)**.
- **Adjust meter readings:** in **Developer Tools → Actions**, run
  - 🇳🇱 `esphome.s0tool_meterstand_water` / `esphome.s0tool_meterstand_kwh`
  - 🇬🇧 `esphome.s0tool_meter_reading_water` / `esphome.s0tool_meter_reading_kwh`
- **Update notifications:** [![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgist.github.com%2Fhuizebruin%2Fcc87171b7974517497fbb55cd4bef83e)

---

## 📋 Compatible Meters

See the full compatibility table on **[s0tool.nl](https://s0tool.nl)**, or view and report tested meters on GitHub:

- **Water meters:** Elster V200, Itron Aquadis+, Sensus 620, Maddalena CD SD Plus, Actaris Single-Jet, Zenner MNK-RP-N, Kamstrup Multical 21, Diehl Hydrus — **[Discussion #57](https://github.com/huizebruin/s0tool/discussions/57)**
- **kWh meters (S0):** Eastron SDM120/SDM220, ABB B23/B24, Schneider iEM3000, Carlo Gavazzi EM24/EM340, Finder 7E.23/7E.36, Eltako DSZ15D — **[Discussion #250](https://github.com/huizebruin/s0tool/discussions/250)**

---

## 🐛 Troubleshooting & Support

- 📖 **Troubleshooting & USB drivers:** [s0tool.nl/troubleshooting.html](https://s0tool.nl/troubleshooting.html)
- ❓ **FAQ:** [s0tool.nl/faq.html](https://s0tool.nl/faq.html)
- 💬 **Community & help:** [Huizebruin Discord](https://discord.gg/AskpfnY)
- 🐛 **Bugs & feature requests:** open an [Issue](https://github.com/huizebruin/s0tool/issues)
- 💖 **Support the project:** [PayPal](https://paypal.me/huizebruin) • [Ko-fi](https://ko-fi.com/W7W4QU9ZX) • ⭐ star this repository

---

## 🤝 Contributing

Contributions are welcome! Please read **[CONTRIBUTING.md](CONTRIBUTING.md)** before submitting a pull request. Thanks to all [contributors](https://github.com/huizebruin/s0tool/graphs/contributors)!

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
Copyright (c) 2021 - 2026 Huizebruin.nl / S0tool.nl

**Brand & Trademarks:** While the firmware and configuration files are open source under the MIT License, the **S0tool** name, logos, and branding remain the property of [Huizebruin.nl](https://www.huizebruin.nl) / [S0tool.nl](https://s0tool.nl) — see [TRADEMARKS.md](TRADEMARKS.md).

---

<div align="center">

Created by **Wobbe** ([Huizebruin.nl](https://www.huizebruin.nl) • [S0tool.nl](https://s0tool.nl))
Powered by [ESPHome](https://esphome.io) & [ESP Web Tools](https://esphome.github.io/esp-web-tools/)
Made with ❤️ for the Home Assistant community

</div>

<!-- Badge Links -->
[commits-shield]: https://img.shields.io/github/commit-activity/m/huizebruin/s0tool.svg
[commits]: https://github.com/huizebruin/s0tool/commits/main
[github-last-commit]: https://img.shields.io/github/last-commit/huizebruin/s0tool.svg?style=plastic
[github-master]: https://github.com/huizebruin/s0tool/commits/main
[license-shield]: https://img.shields.io/github/license/huizebruin/s0tool.svg
[discord-shield]: https://img.shields.io/discord/723629686093119650.svg?logo=discord&color=7289da
[discord]: https://discord.gg/AskpfnY
[contributors-url]: https://github.com/huizebruin/s0tool/graphs/contributors
[contributors-shield]: https://img.shields.io/github/contributors/huizebruin/s0tool.svg
[stars-shield]: https://img.shields.io/github/stars/huizebruin/s0tool.svg
[stars-url]: https://github.com/huizebruin/s0tool/stargazers
[issues-shield]: https://img.shields.io/github/issues/huizebruin/s0tool.svg
[issues-url]: https://github.com/huizebruin/s0tool/issues
