## Hardware Testing

* Power-on verification (battery + solar)
* Sensor initialization check
* Wiring verification
* Enclosure durability test
* Environmental exposure check

---

## LoRa Communication Tests

Procedure:

1. Power node and gateway
2. Verify OTAA join success
3. Send test uplink
4. Confirm:
   * Packet received by gateway
   * Packet visible in TTN
   * Packet forwarded successfully

Metrics:

* Packet success rate (<1% loss target)
* RSSI / SNR signal quality
* Join reliability

---

## Data Accuracy Validation

Steps:

1. Compare readings with known references:
   * Temperature → ambient conditions
   * Humidity → environment
   * CO₂ → ~400 ppm baseline
   * Pressure → local weather data

2. Observe trends:
   * No stuck values
   * Smooth changes over time

3. Validate database:
   * Correct formatting
   * Correct timestamps

Dashboard validation:

* Data matches database
* Historical data available (2+ weeks)
* Correct hive mapping

---

## End-to-End Validation

Verify full pipeline:

1. Sensor reading → ESP32
2. LoRa transmission
3. Gateway reception
4. TTN decoding
5. Supabase storage
6. Dashboard visualization

A deployment is successful only when all layers function correctly.