# VajraSense-SIH2026
Decentralized Environmental Intelligence Network via Edge AI and LoRa Mesh (SIH 2026)
# ⛈️ VajraSense: Decentralized Environmental Intelligence Network
**Team Furious | Smart India Hackathon 2026**

## 📌 Problem Statement
Traditional disaster monitoring systems depend on centralized cloud computing. When extreme weather damages power grids and cellular towers, these systems fail—leaving vulnerable communities blind during rapid-onset disasters like flash floods and landslides.

## 💡 Solution: The Zero-Blackout Architecture
VajraSense is an offline-first, multi-hazard environmental intelligence network:
* **Edge AI Inference:** Field nodes process data locally on an ESP32 to calculate risk scores with zero cloud dependency.
* **Infrastructure-Free Telemetry:** Bypasses disabled cellular networks by transmitting encrypted alerts via a peer-to-peer LoRa radio mesh.
* **Tactical Command Dashboard:** The Gateway Hub acts as a localized Wi-Fi access point, serving a real-time risk dashboard to field responders during complete communication blackouts.
<img width="445" height="312" alt="Screenshot 2026-11-29 215257" src="https://github.com/user-attachments/assets/7b565895-ab2f-43bb-a9ed-0ff82a4354bc" />

## 🛠️ Hardware & Tech Stack
* **Compute:** ESP32 NodeMCU (30-pin)
* **Radio:** SX1278 LoRa Transceiver (433 MHz)
* **Sensors:** HC-SR04, MQ-135, SW-420, DHT22
* **Frontend:** HTML5, CSS3, Chart.js

## 📁 Repository Structure
* `VajraSense_FieldNode_AI_TX.ino` — Sensor and Edge AI code.
* `VajraSense_GateWay_RX.ino` — LoRa receiver and local web server code.
* `/web-dashboard` — Real-time web dashboard code.
* `SIH2026-152668_TEAM FURIOUSS.pdf` — Pinout mapping and wiring diagrams.
