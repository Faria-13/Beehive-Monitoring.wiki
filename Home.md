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

---

## High-Level Architecture
```
ESP32 Node → LoRaWAN → TTN Gateway → Edge Function → Supabase → Web App
```
---

