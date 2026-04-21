3.1 ESP32 Node

The Beehive Monitoring System uses the Heltec WiFi LoRa 32 V3 as the primary IoT node.

Key Features
Integrated ESP32-S3 microcontroller
Built-in SX1262 LoRa transceiver
Onboard Battery Management System (BMS) for Li-ion batteries
Low-power deep sleep support for long-term deployment
Pin Configuration

The ESP32 interfaces with sensors using the I²C protocol:

SDA (Data Line): GPIO 39
SCL (Clock Line): GPIO 40
Power Control Pins: Used to enable/disable sensors for power optimization
ADC Pin (Battery Monitoring): GPIO 1
Control Pin for ADC: GPIO 37

These pins were selected to:

Support multiple sensors on a shared I²C bus
Enable low-power operation by selectively powering sensors
Allow battery voltage monitoring for health tracking