# # 🥛 Safe Milk – Smart Milk Adulteration Detector

A compact, portable, **ESP32-C3** based multi-sensor embedded device designed to detect common milk adulterants (water dilution, urea, detergents, starch, and synthetic additives) in real time and display purity results on an **OLED screen**.

---

## 🔍 Problem Statement
Milk adulteration is a widespread health concern at household and local dairy collection levels. Existing laboratory tests are expensive, slow, and require technical expertise, making quick everyday testing impractical.

## 💡 Proposed Solution
**Safe Milk** combines four physical and chemical parameters using low-power sensors connected to an **ESP32-C3 microcontroller** to classify milk samples into **Pure**, **Water Added**, or **Adulterated** within seconds.

---

## 🛠️ Hardware & Components Used

| Component | Model / Specification | Purpose |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32-C3 | Core processing, sensor fusion & Wi-Fi/BLE capability |
| **pH Sensor** | PH4502C | Measures acidity/alkalinity (detects detergents, soda, urea) |
| **TDS / Conductivity Sensor** | Analog TDS Sensor | Measures dissolved ions & water dilution |
| **Color Sensor** | TCS34725 (I2C) | Detects abnormal RGB color shifts / synthetic additives |
| **Turbidity Sensor** | TSW-30 | Measures cloudiness / suspended particles |
| **Display** | 0.91" OLED (I2C) | Displays real-time sensor readings and purity verdict |

---

## 🔄 System Flowchart

*(Upload your flowchart image as `flowchart.png` in this repository so it renders automatically below)*

![Project Flowchart](flowchart.png)

---

## ⚙️ Working Process
1. **Sample Immersion:** The sensor probe array is dipped into a small milk sample.
2. **Data Acquisition:** The ESP32-C3 reads analog values from the pH, TDS, and Turbidity sensors along with I2C RGB data from the TCS34725 color sensor.
3. **Threshold & Logic Evaluation:** Sensor readings are compared against calibrated pure-milk baseline ranges.
4. **Instant Output:** The 0.91" OLED display shows the live parameters and final quality status (`PURE` / `ADULTERATED`).

---

## 🚀 Project Status
- [x] System Architecture & Flowchart Design
- [x] Hardware Component Selection & Circuit Planning
- [ ] Firmware Calibration & Threshold Tuning (In Progress)
- [ ] Compact Enclosure Prototype

---

## 👨‍💻 Author
**Gautam**  
B.Tech CSE (AI & ML) – Hindustan College of Science and Technology (HCST), Mathura
Milk-adulteration-detector-device-
ESP32-C3 based Smart Milk Adulteration Detector using pH, TDS conductivity, TCS34725 color, and TSW-30 turbidity sensors with OLED display.
