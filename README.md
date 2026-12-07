<div align="center">
  <img src="assets/Captura de tela 2026-12-07 005055.png" alt="APARTI Logo" width="160" />
</div>

# 🏛️ APARTI: Archaeological Portable Automated Reflectance Transformation Imaging (`APARTI`)

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![ESP32](https://img.shields.io/badge/Hardware-ESP32%20%2F%20ESP32--CAM-red?style=for-the-badge)
![Open Hardware](https://img.shields.io/badge/Open-Hardware%20%2F%20STL-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

**APARTI** (Archaeological Portable Automated Reflectance Transformation Imaging) is an open-source, portable, and automated Reflectance Transformation Imaging (RTI) device designed to document surface micro-relief on archaeological artifacts both in the field and in storage facilities[cite: 21, 22]. Developed by the *Sanja Tronic* robotics team (SESI 182 Educational Center, São José dos Campos, SP), it bridges the gap between the rigid dome lighting geometry and the portability of Highlight RTI (H-RTI)[cite: 21, 22].

---

## 🎯 Problem Statement & Context
Analyzing micro-relief on archaeological artifacts (such as eroded inscriptions, tool marks, and coinage) using traditional RTI is heavily constrained by what the team defines as the **CTA (Cost, Time, and Access)** problem[cite: 21, 23]:
* **Cost:** Commercial RTI domes are imported, fragile, and exceptionally expensive, typically ranging from BRL 48,000 to BRL 200,000[cite: 23].
* **Time:** Traditional workflows require 5 to 8 hours of work without transport, while physical shipping of delicate artifacts to specialized laboratories can take anywhere from a day to six months[cite: 21, 23].
* **Access:** Survey data indicates that only 15% of Brazilian archaeologists are familiar with RTI and fewer than 5% know how to operate it, with interviewees citing the existence of only two commercial dome machines in the entire country[cite: 23].

APARTI resolves these barriers by providing a lightweight, low-cost, automated device built with 3D-printable parts and microcontroller-driven automation[cite: 21, 22].

---

## 🚀 Key Features & Architecture

* **Automated Dome Geometry:** Combines a fixed hemispherical dome configuration with a motorized curved LED light array that rotates around the stationary object, ensuring standardized and repeatable capture parameters[cite: 21, 29].
* **Standalone Microcontroller Control:** Powered by an **ESP32** microcontroller and an **ESP32-CAM** module, allowing complete automation of capture sequences (18, 30, or 36 frames) via an OLED menu interface and saving files directly to an SD card without requiring an active computer connection during fieldwork[cite: 29].
* **Independent Reference Sphere:** Incorporates a reflective sphere within the field of view to serve as an independent reference for light-direction estimation[cite: 24, 30].
* **Modular Open Hardware:** Designed in Autodesk Inventor and 3D-printed using **PETG** filament for dimensional stability, moisture resistance, and ease of field transport/maintenance[cite: 33].

---

## 📂 Repository Structure (Extracted Environment)

Since the project package is extracted in the repository root, the directory layout includes:
* `assets/` — Visual assets, including the project logo (`logo.png`) and technical diagrams[cite: 30, 31, 32]
* `firmware/` — Arduino source code and configuration files for the ESP32 and ESP32-CAM modules[cite: 29, 32]
* `stl/` — 3D printing files (`.stl`) for the structural domes, camera housing, light arm, and mechanical components[cite: 28, 33]
* `manual/` — Assembly instructions, wiring guides, and maintenance documentation[cite: 28]

---

## 🛠️ How to Use

### Prerequisites
* Arduino IDE installed on your computer with ESP32 board support configured[cite: 32].
* 3D printer and PETG filament to fabricate structural components[cite: 33].
* Basic electronic components: ESP32 development board, ESP32-CAM, 5V white LED strip on a curved arm, 2 servomotors, OLED display, 3 tactile buttons, 9V battery or DC power jack, and a step-down voltage regulator[cite: 29].

### Step-by-Step Execution
1. 3D print the structural parts using the files provided in the repository (ensure the inner dark dome is printed in black filament to minimize internal reflections)[cite: 33].
2. Assemble the electronics following the wiring schematic (connecting buttons to pins 23, 25, and 26; OLED display via I²C pins 21 and 22; and servos to pins D18 and D19)[cite: 32].
3. Flash the firmware onto the ESP32 and ESP32-CAM modules using the Arduino IDE[cite: 32].
4. Place the target artifact on a stable surface alongside the reference reflective sphere, position the APARTI dome over it, and select your capture sequence (18, 30, or 36 photos) using the onboard OLED menu[cite: 29, 35].
5. Transfer the SD card files to a computer and process them using free software packages such as *RelightLab*, *RTIBuilder*, or *RTIViewer*[cite: 36].

---

## 📚 References
* **Bentkowska-Kafel, A. et al. (2015).** *Digital Techniques for Documenting and Preserving Cultural Heritage*. Routledge.
* **Brooke, J. (1996).** *SUS: a "quick and dirty" usability scale*. In Usability Evaluation in Industry (pp. 189-194). Taylor & Francis.
* **Cohen, J. (1968).** *Weighted kappa: nominal scale agreement with provision for scaled disagreement or partial credit*. Psychological Bulletin, 70(4), 213-220.
* **MacDonald, L. et al. (2017).** *Applications of Reflectance Transformation Imaging for Documentation and Surface Analysis in Conservation*. Journal of Cultural Heritage.
* **Malzbender, T., Gelb, D., & Wolters, H. (2001).** *Polynomial Texture Maps*. In SIGGRAPH 2001 Proceedings. ACM.
* **Mudge, M. et al. (2006).** *New Reflection Transformation Imaging Methods for Rock Art and Multiple-Viewpoint Display*. VAST International Symposium.
* **Pintus, R. et al. (2019).** *State-of-the-art in Multi-Light Image Collections for Surface Visualization and Analysis*. Computer Graphics Forum, 38(3).
* **Wilson, E. B. (1927).** *Probable inference, the law of succession, and statistical inference*. Journal of the American Statistical Association, 22(158), 209-212.
