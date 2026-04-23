# Known Issues & Limitations

## Solar and Battery Instability

The current power system demonstrated instability during testing and deployment due to limitations in the solar charging component.

Key observations:

* The solar panel used in the system provided inconsistent charging performance under real-world conditions
* Charging efficiency decreased significantly during low-light conditions (cloud cover, shade, seasonal variation)
* The ESP32 node may experience reduced uptime if battery charge is not maintained

Important note:

* The system is designed to meet the project requirement of operating for up to one year on battery power without manual intervention
* However, the quality and efficiency of the selected solar panel may limit its ability to consistently maintain battery levels over long-term deployment

Impact:

* Potential long-term degradation of battery charge if solar input is insufficient
* Increased likelihood of maintenance or battery replacement in extended deployments
* Reduced reliability in environments with limited sunlight exposure

Limitation:

While the system is capable of long-duration operation, the current solar implementation is not optimal and may hinder performance in future deployments. A higher-quality or higher-capacity solar solution would improve system reliability.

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

The system currently lacks adaptive mechanisms (e.g., retry strategies, antenna optimization, or dynamic placement adjustments) to ensure consistent LoRaWAN connectivity in constrained environments.

---

## Environmental Interference

Environmental conditions significantly impacted both communication performance and overall system reliability.

Key observations:

* The beehive installation is positioned close to the ground, limiting line-of-sight for LoRa transmission
* Obstructions such as vegetation, terrain, and hive structure reduce signal propagation
* Rochester’s environmental conditions introduce additional challenges:
  * Frequent cloud cover affecting solar charging
  * Rain, humidity, and temperature fluctuations impacting hardware
  * Seasonal variability affecting both RF performance and power generation

Impact:

* Reduced LoRa signal quality (lower RSSI and SNR)
* Increased packet loss and communication instability
* Reduced solar charging efficiency and battery longevity

Limitation:

The system is sensitive to environmental conditions and placement. Performance may vary significantly depending on deployment location and weather patterns.

---

## Deployment Constraints

The combined effects of power limitations, communication reliability, and environmental interference introduce constraints on deployment flexibility.

Key constraints:

* Optimal placement requires:
  * Adequate sunlight exposure
  * Clear LoRa transmission path to gateway
  * Secure and weather-resistant mounting
* Trade-offs exist between:
  * Ideal RF placement (elevated, unobstructed)
  * Practical hive placement (ground-level, protected)

Future deployments should consider:

* Improved solar panel quality and power management
* Elevated antenna positioning for better signal propagation
* Optimized gateway placement relative to hive location
* Enhanced weatherproofing and environmental resilience