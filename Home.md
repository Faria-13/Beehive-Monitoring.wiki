_‐ This will be Drew's Intro and will have links to all pages_

### ** Beehive Monitoring System**

## Overview
The Beehive Monitoring System is a low-power, long-range IoT solution designed to monitor hive health in remote environments.

The system collects environmental data (temperature, humidity, CO₂, pressure) using sensor nodes and transmits it via LoRaWAN to a centralized backend for storage, processing, and visualization.

---

## Key Features
- Real-time sensor monitoring (10-minute intervals)
- LoRaWAN-based long-range communication (no Wi-Fi required)
- Multi-hive support via a single gateway
- SMS alerts for abnormal conditions
- No-data detection for sensor failures
- Role-based access control

---

## System Architecture
[Sensor Node] → [LoRaWAN] → [Gateway] → [Backend/API] → [Database]

---

## Repository Structure (Relevant)
- `ESP32 / Firmware` → Sensor node logic and transmission  
- `Backend / Edge Functions` → Payload parsing and ingestion  
- `Database` → Supabase schema and storage  

---

## Documentation Pages
- Architecture
- Hardware Setup
- Firmware
- LoRaWAN Setup
- Backend & Database
- Deployment Guide
- Troubleshooting
