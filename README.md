# 🐄 Smart Animal Alert and Prevention System
### *Using Artificial Intelligence and Internet of Things*

<p align="center">
  <img src="https://img.shields.io/badge/AI-YOLOv8-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/IoT-ESP32--CAM-orange?style=for-the-badge&logo=arduino" />
  <img src="https://img.shields.io/badge/Alert-Telegram%20API-26A5E4?style=for-the-badge&logo=telegram" />
  <img src="https://img.shields.io/badge/Platform-Arduino-00979D?style=for-the-badge&logo=arduino" />
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" />
</p>

---

## 📖 Overview

The **Smart Animal Alert and Prevention System** is an AI-powered IoT solution designed to protect agricultural farmlands from animal intrusions. The system integrates a **YOLOv8 deep learning model** with an **ESP32-CAM** module and multiple IoT sensors to detect animals in real-time, trigger automated deterrents, and instantly notify farmers via **Telegram**.

This project addresses one of the most persistent challenges in rural India — crop damage caused by wild and stray animals — with a cost-effective, automated, and intelligent surveillance solution deployable in remote agricultural environments.

---

## 💡 Motivation

> *India's agricultural economy supports the majority of its rural population. Yet, wild animals such as monkeys, wild boars, cattle, and deer cause significant crop damage — especially at night — making manual monitoring impractical and unsafe.*

- Rising human-animal conflicts due to deforestation and urban expansion
- Farmers lose substantial income to crop damage and spend long hours on manual watch
- Existing solutions (fencing, scarecrows) are expensive, unreliable, and do not provide real-time intelligence
- A need exists for a **low-cost, intelligent, and fully automated** system that operates 24/7

---

## ❗ Problem Statement

Conventional animal prevention methods lack:
- ✗ Real-time tracking and precision detection
- ✗ Automation and intelligent decision-making
- ✗ Cost-effectiveness for rural deployment
- ✗ Night-time reliability
- ✗ Instant farmer notification

> **Goal:** Develop a system that automatically identifies animal intrusions, minimizes false alarms, sends real-time notifications, and deters animals — all without requiring constant human intervention.

---

## ✨ Features

- 🔍 **Real-Time Animal Detection** using YOLOv8 object detection model
- 📷 **Continuous Image Capture** via ESP32-CAM AF module
- 🌡️ **Multi-Sensor Fusion** (PIR, Ultrasonic, IR, LDR, DHT11) for enhanced reliability
- 🌙 **Night-Time Detection** supported by LDR and sensor fusion
- 🔔 **Automated Deterrents** — buzzers and high-intensity LEDs activated on intrusion
- 📱 **Instant Telegram Alerts** with captured images, animal type, distance, temperature, and humidity
- ☁️ **ThingSpeak Cloud Integration** for real-time data monitoring
- ⚡ **Low Alert Latency** — alert delivery in under 4 seconds
- 💸 **Low-Cost & Rural-Ready** hardware design

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     SMART ANIMAL ALERT SYSTEM                   │
├───────────────────┬───────────────────┬─────────────────────────┤
│  IMAGE ACQUISITION│   AI DETECTION    │   ALERT & PREVENTION    │
│  & SENSOR MODULE  │     MODULE        │       MODULE            │
│                   │                   │                         │
│  ┌─────────────┐  │  ┌─────────────┐  │  ┌───────────────────┐  │
│  │ ESP32-CAM   │──┼─▶│  YOLOv8     │──┼─▶│  Buzzer & LED     │  │
│  └─────────────┘  │  │  Detection  │  │  │  Deterrents       │  │
│  ┌─────────────┐  │  └──────┬──────┘  │  └───────────────────┘  │
│  │ PIR Sensor  │  │         │         │  ┌───────────────────┐  │
│  │ Ultrasonic  │──┼─▶ Sensor Fusion   │  │  Telegram Alert   │  │
│  │ IR Sensor   │  │  (Validation)     │  │  (Image + Data)   │  │
│  │ LDR Sensor  │  │                   │  └───────────────────┘  │
│  │ DHT11       │  │                   │  ┌───────────────────┐  │
│  └─────────────┘  │                   │  │  ThingSpeak Cloud │  │
│                   │                   │  │  Dashboard        │  │
│                   │                   │  └───────────────────┘  │
└───────────────────┴───────────────────┴─────────────────────────┘
```

---

## 🔧 Methodology / Working

The system operates through three integrated modules:

### 1. 📸 Image Acquisition and Sensor Monitoring Module
- The **ESP32-CAM** continuously captures images/video frames of the farmland
- Multiple IoT sensors operate simultaneously to gather environmental data:
  - **PIR** detects motion via heat signatures
  - **Ultrasonic** measures object distance (2–400 cm)
  - **IR** detects ground-level movement
  - **LDR** adjusts detection sensitivity based on ambient light
  - **DHT11** monitors temperature and humidity
- Combined vision + sensor data reduces false alarms from wind, shadows, or vegetation movement

### 2. 🧠 AI-Based Animal Detection Module
- Captured frames are **pre-processed** (resized, normalized, noise-reduced)
- **YOLOv8** processes each frame, generating bounding boxes and confidence scores
- Only detections exceeding a predefined **confidence threshold** trigger alerts
- Visual detection is cross-validated with sensor data (**sensor fusion**) for maximum accuracy

### 3. 🚨 Alert and Prevention Module
- **Deterrents activated:** Buzzer sounds and high-intensity LEDs flash to scare away animals
- **Telegram notification** sent with: animal type, captured image, distance, temperature, humidity, and timestamp
- Data logged to **ThingSpeak Cloud** for continuous monitoring and analysis

---

## 🖥️ Flowchart

> *System activity flowchart showing the complete detection-to-alert pipeline*

![Flowchart](images/flowchart.png)

```
Start → Initialize ESP32-CAM → Capture Image of Farmland
   ↓
Is Animal Detected? (YOLOv8)
   ├── YES → Trigger Buzzer & Flash LEDs → Send Real-Time Alert via Telegram → ThingSpeak Cloud
   └── NO  → Monitor Other Sensors (PIR, Ultrasonic, IR, LDR, DHT11)
                  ↓
            Is Threat Detected by Sensors?
                  ├── YES → Send Alert Message via Telegram API
                  └── NO  → Continue Monitoring Sensors → End / Loop
```

---

## 📐 Circuit Diagram

> *Virtual circuit connections showing all hardware components*

![Circuit Diagram](images/circuit_diagram.png)

**Key Connections:**
- ESP32-CAM ↔ Wi-Fi Cloud (ThingSpeak)
- ESP32 DevKit ↔ PIR, Ultrasonic, IR, LDR, DHT11 sensors
- ESP32 DevKit ↔ Buzzer & LEDs (deterrent output)
- Regulated 9V Battery → Power Module → All components

---

## 🔩 Hardware Requirements

| Component | Specification | Purpose |
|-----------|--------------|---------|
| **ESP32-CAM Module** | Integrated camera + Wi-Fi, low-power MCU | Real-time image capture and wireless transmission |
| **ESP32 DevKit** | Dual-core MCU, Wi-Fi/Bluetooth | Sensor data processing and system control |
| **PIR Sensor** | Infrared motion sensor | Animal motion detection via heat signature |
| **Ultrasonic Sensor** | HC-SR04 (range: 2–400 cm) | Distance measurement for animal proximity |
| **IR Sensor** | Infrared proximity sensor | Ground-level motion detection |
| **LDR Sensor** | Light Dependent Resistor | Ambient light monitoring (day/night switching) |
| **DHT11 Sensor** | Temperature & Humidity sensor | Environmental condition monitoring |
| **Buzzer** | Electronic buzzer | Auditory deterrent to scare animals |
| **High-Intensity LEDs** | Bright LED array | Visual deterrent and field illumination |
| **Power Module** | 5V regulated supply | Stable power delivery to all components |
| **9V Battery** | Regulated power source | Portable power supply |

---

## 💻 Software Requirements

| Software / Tool | Purpose |
|----------------|---------|
| **Arduino IDE** | Firmware development for ESP32 |
| **Python 3.x** | YOLOv8 model inference and processing |
| **YOLOv8 (Ultralytics)** | Deep learning object detection model |
| **Telegram Bot API** | Real-time alert notifications with images |
| **ThingSpeak** | IoT cloud platform for data visualization |
| **OpenCV** | Image preprocessing (resize, normalize, denoise) |

### Python Dependencies

```bash
pip install ultralytics
pip install opencv-python
pip install python-telegram-bot
pip install requests
pip install thingspeak
```

---

## 🧩 Components Used

<details>
<summary><strong>Click to expand component details</strong></summary>

### ESP32-CAM Module
- Integrated OV2640 camera with autofocus
- Built-in Wi-Fi for wireless image transmission
- Low power consumption — ideal for battery-powered field deployment

### YOLOv8 Model
- State-of-the-art real-time object detection
- Generates bounding boxes and confidence scores per frame
- Fine-tunable for custom animal classes (cows, dogs, monkeys, wild boars)

### Sensor Array
- **PIR:** Detects body heat movement in the field
- **Ultrasonic:** Confirms physical presence of an animal within range
- **IR:** Captures low-level ground movement (e.g., small animals)
- **LDR:** Switches the system between day and night detection modes
- **DHT11:** Logs environmental data alongside every alert

### Alert System
- **Telegram Bot:** Sends instant push notifications with annotated images to the farmer's smartphone
- **ThingSpeak Dashboard:** Provides a live cloud-based monitoring interface

</details>

---

## 📊 Results and Analysis

The system was tested in a real agricultural field environment with the following animals: **cows, dogs, monkeys, and wild boars**, across varying lighting and environmental conditions.

### 📋 Case Studies

| Case | Activity | Result | Outcome |
|------|----------|--------|---------|
| **Case 1** | Daytime Animal Detection | YOLOv8 detected cows and dogs using bounding boxes + confidence scores | ✅ Accurate detection with full intrusion data (type, temp, humidity, time) |
| **Case 2** | Night-Time Detection | LDR + PIR sensor fusion enabled dark environment detection | ✅ Reliable low-light detection with timestamp validation |
| **Case 3** | Environmental Motion Disturbance | Wind/vegetation movement triggered sensor check | ✅ False alarms minimized; alert only after AI + sensor double-validation |
| **Case 4** | Real-Time Alert Response | Full pipeline from detection to Telegram notification | ✅ Alert delivered in under 4 seconds with captured image |

### 📸 Detection and Alert Screenshots





> *Telegram alert notifications received on farmer's smartphone*

![Telegram Alerts](images/telegram_alerts.png)



---

## 📈 Performance Metrics

| Metric | Observation | Outcome |
|--------|-------------|---------|
| **Animal Detection Accuracy** | Tested on cows, dogs, monkeys, wild boars | High accuracy with YOLOv8 model |
| **Alert Response Time** | Mean alert delivery time | **< 4 seconds** |
| **Real-Time Monitoring** | Continuous image capture + sensor polling | Practical distant farmland tracking |
| **Night-Time Detection** | LDR sensor + sensor fusion | Accurate low-light detection |
| **False Alarm Rate** | Environmental disturbances (wind, shadows) | Significantly reduced via sensor fusion |



> *The graph above shows detection accuracy, alert response time (sec), and false alarm rate across performance metrics. Detection time is near-instantaneous; Telegram notification adds a 2–4 second network delay.*

---

## 🆚 Comparison with Existing Systems

| System | Technology | Real-Time Alerts | Sensor Fusion | Auto Deterrent | Low-Light Detection |
|--------|-----------|:----------------:|:-------------:|:--------------:|:-------------------:|
| Sensor-Based Systems | PIR, Ultrasonic | ❌ Limited | ❌ No | ❌ No | ⚠️ Poor |
| Vision-Based Systems | CCTV + CNN | ⚠️ Partial | ❌ No | ❌ No | ⚠️ Moderate |
| GSM Alert Systems | Motion Sensors + GSM | ✅ Yes | ❌ No | ❌ No | ⚠️ Poor |
| Hybrid AI Systems | Camera + Basic Sensors | ✅ Yes | ⚠️ Limited | ⚠️ Limited | ⚠️ Moderate |
| **Proposed System** | **YOLOv8 + ESP32-CAM + IoT** | ✅ **Yes** | ✅ **Yes** | ✅ **Yes** | ✅ **High** |

---

## ✅ Conclusion

The **Smart Animal Alert and Prevention System** successfully demonstrates that integrating **AI-powered computer vision (YOLOv8)** with **IoT sensor fusion** yields a highly accurate, responsive, and cost-effective solution for agricultural intrusion detection. Key achievements include:

- High animal detection accuracy across species and lighting conditions
- Real-time Telegram alerts delivered in under 4 seconds
- Significant reduction in false alarms through multi-sensor validation
- Automated deterrents that reduce crop damage without human intervention
- A deployable, affordable hardware prototype suitable for rural farming environments

---

## 🚀 Future Enhancements

- ☀️ **Solar Power Integration** — Enable off-grid continuous operation in remote fields
- 📡 **LoRa Long-Range Communication** — Extend monitoring coverage across large farms without Wi-Fi dependency
- 🎥 **Multi-Camera Support** — Scale detection across multiple farmland zones simultaneously
- 📱 **Dedicated Mobile App** — Build a custom farmer-facing app with live feed, alert history, and analytics
- 🤖 **Enhanced AI Models** — Train custom YOLOv8 models on region-specific animal datasets for higher precision
- 🔋 **Energy Harvesting** — Combine solar panels with efficient sleep-cycle firmware for sustainable operation
- 🗺️ **GPS Tagging** — Add location coordinates to every alert for precise incident mapping

---

## 👥 Authors

| Name | Institution | Email |
|------|------------|-------|
| **P. Sai Praveen** | VR Siddhartha Engineering College, Vijayawada, A.P | saipraveen18112004@gmail.com |
| **K. Rama Krishna** | VR Siddhartha Engineering College, Vijayawada, A.P | kramakrishna@vrsiddhartha.ac.in |
| **M. Hemanth** | VR Siddhartha Engineering College, Vijayawada, A.P | mhemanth575@gmail.com |
| **G. Jehu Hemanth** | VR Siddhartha Engineering College, Vijayawada, A.P | jehuhemanth7@gmail.com |

*Siddhartha Academy of Higher Education Deemed to be University*

---

## 📚 References

1. Redmon et al., *You Only Look Once: Unified, Real-Time Object Detection*, CVPR 2016
2. Redmon & Farhadi, *YOLOv3: An Incremental Improvement*, arXiv 2018
3. Bochkovskiy et al., *YOLOv4: Optimal Speed and Accuracy of Object Detection*, arXiv 2020
4. Jocher et al., *YOLOv8 by Ultralytics*, Ultralytics Documentation, 2023
5. He et al., *Deep Residual Learning for Image Recognition*, CVPR 2016
6. Kamilaris & Prenafeta-Boldú, *Deep Learning in Agriculture: A Survey*, 2018
7. Liakos et al., *Machine Learning in Agriculture*, Sensors, 2018
8. Wolfert et al., *Big Data in Smart Farming*, Agricultural Systems, 2017
9. Ray, *IoT for Smart Agriculture*, Journal of Ambient Intelligence, 2017
10. Hossain et al., *Smart Agriculture Monitoring with IoT*, IEEE IoT Journal, 2019

---

## 📄 License

This project is intended for academic and research purposes.  
© 2024 VR Siddhartha Engineering College — Siddhartha Academy of Higher Education

---

<p align="center">
  <i>⭐ If this project helped you, consider giving it a star!</i>
</p>
