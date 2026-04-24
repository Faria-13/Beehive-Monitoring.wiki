# Beehive Monitoring System
## Overview
The Beehive Monitoring System is a low-power, long-range IoT solution designed to monitor hive health in remote environments. The system collects environmental data (temperature, humidity, CO₂, pressure) using sensor nodes and transmits it via LoRaWAN to a centralized backend for storage, processing, and visualization.

Beekeepers receive instant SMS alerts when something goes wrong and can monitor their hives remotely through a web dashboard — no manual inspection required.

---

## Key Features
- Real-time sensor monitoring (10-minute intervals)
- LoRaWAN-based long-range communication (no Wi-Fi required)
- Multi-hive support via a single gateway
- SMS alerts for abnormal conditions
- No-data detection for sensor failures
- Impossible reading detection and sensor malfunction alerts
- Solar-powered with 12+ month battery life
- Role-based access control (admin and beekeeper roles)


## Documentation Pages

### System
- [1. User Documentation](https://github.com/Faria-13/Beehive-Monitoring/wiki/1.-User-Documentation) — Getting started, managing hives, understanding data
- [2. System Architecture](https://github.com/Faria-13/Beehive-Monitoring/wiki/2.-System-Architecture) — Architecture diagram, data flow, and tech stack

### Hardware & Firmware
- [3. System Hardware](https://github.com/Faria-13/Beehive-Monitoring/wiki/3.-System-Hardware) — ESP32 node, sensors, power system, and wiring
- [4. Firmware Documentation](https://github.com/Faria-13/Beehive-Monitoring/wiki/4.-Firmware-Documentation) — Sensor reading, LoRa transmission, deep sleep

### Network
- [5. LoRaWAN and TTN Documentation](https://github.com/Faria-13/Beehive-Monitoring/wiki/5.-LoraWAN-and-TTN-documentation) — Gateway setup, TTN configuration, payload decoder

### Backend
- [6. Database System Documentation](https://github.com/Faria-13/Beehive-Monitoring/wiki/6.-Database-System-Documentation) — Supabase schema, edge functions, security, and authentication

### Frontend
- [7. Web Application (Developer's Guide)](https://github.com/Faria-13/Beehive-Monitoring/wiki/7.-Web-Application-(Developer's-Guide)) — React app structure, components, and routing

### Operations
- [8. Alerts System](https://github.com/Faria-13/Beehive-Monitoring/wiki/8.-Alerts-System) — Threshold alerts, SMS alerts, no-data detection
- [9. System Administration Guide](https://github.com/Faria-13/Beehive-Monitoring/wiki/9.-System-Administration-Guide) — Installation, configuration, maintenance
- [Testing and Validation](https://github.com/Faria-13/Beehive-Monitoring/wiki/Testing-and-Validation) — Hardware, LoRa, and data accuracy testing

### Deployment Guide

https://docs.google.com/document/d/e/2PACX-1vRd_OUaihN0_uo89ob_NWiHnhdSqAIYH2vMNC10n7WhsdGQicR1OigNnBtjrZyFUaKWpgFCXQhDT9PR/pub

### Reference
- [Known Issues and Limitations](https://github.com/Faria-13/Beehive-Monitoring/wiki/Known-Issues-and-Limitations)
- [Future Improvements](https://github.com/Faria-13/Beehive-Monitoring/wiki/Future-Improvements)
