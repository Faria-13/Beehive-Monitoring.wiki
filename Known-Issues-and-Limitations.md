## Solar and Battery Instability

The current power system exhibited instability during testing and deployment. The solar panel used in the system provided insufficient and inconsistent charging under real-world conditions.

Key observations:

* The solar panel output was not always sufficient to maintain battery charge levels
* Charging performance degraded significantly during low-light conditions (cloud cover, shade, seasonal variation)
* The ESP32 node occasionally experienced reduced uptime or unreliable operation due to insufficient power

Impact:

* Reduced reliability of continuous data collection
* Increased need for manual intervention or battery replacement
* Potential deviation from the project requirement of long-term unattended operation

Limitation:

The selected solar panel and charging configuration are not optimized for sustained outdoor deployment in variable climates and may require redesign or higher-capacity components.

---

## LoRa Join Reliability

LoRaWAN connectivity, specifically OTAA join reliability, was inconsistent during testing.

Key observations:

* Initial network join attempts occasionally failed or required multiple retries
* Signal strength was highly dependent on physical placement of the node and gateway
* Reliable connectivity required careful positioning and environmental tuning

Impact:

* Delayed or failed data transmission during startup or wake cycles
* Increased power consumption due to repeated join attempts
* Reduced overall system reliability

Limitation:

The system currently lacks adaptive mechanisms (e.g., retry strategies, alternative placement strategies, or antenna optimization) to ensure consistent LoRaWAN connectivity in constrained environments.

---

## Environmental Interference

Environmental conditions significantly impacted both communication performance and overall system reliability.

Key observations:

* The beehive installation is located close to the ground, limiting line-of-sight for LoRa transmission
* Obstructions such as vegetation, terrain, and hive structure reduce signal propagation
* Rochester’s climate introduces additional challenges:
  * Frequent cloud cover affecting solar charging
  * Rain, humidity, and temperature fluctuations impacting hardware
  * Seasonal variability affecting both power and RF performance

Impact:

* Reduced LoRa signal quality (lower RSSI and SNR)
* Increased packet loss and communication instability
* Reduced solar charging efficiency and battery longevity

Limitation:

The system is highly sensitive to deployment environment. Performance may vary significantly depending on placement, elevation, and local weather conditions.

---

## Deployment Constraints

The combined effects of power limitations, communication reliability, and environmental interference introduce constraints on deployment flexibility.

Key constraints:

* Optimal placement requires:
  * Adequate sunlight exposure
  * Clear LoRa transmission path to gateway
  * Physical stability and weather protection
* Trade-offs exist between:
  * Ideal RF placement (elevated, unobstructed)
  * Practical hive placement (ground-level, protected)

Future deployments should consider:

* Improved solar and battery design
* Elevated antenna placement
* Optimized gateway positioning
* Environmental hardening of hardware components