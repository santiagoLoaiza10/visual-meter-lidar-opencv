<div align="center">

# Visual Meter — Contactless Dimensional Metrology (Android + OpenCV + LiDAR)

**Mobile computer vision & solid-state LiDAR sensor-fusion system for industrial gap and clearance inspection**  
*Presented at Renault Transformation Day 2026 · GEPAR Research Group — Universidad de Antioquia (UdeA)*

![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android%20Studio-%233DDC84.svg?style=for-the-badge&logo=android-studio&logoColor=white)
![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=black)
![YDLidar GS2](https://img.shields.io/badge/YDLidar_GS2-921.6_kbps_USB--OTG-%2300897B.svg?style=for-the-badge)
![Institutional Software](https://img.shields.io/badge/IP-UdeA_%2F_GEPAR_Proprietary-%231B5E20.svg?style=for-the-badge)

</div>

> **Intellectual Property Notice:** **Visual Meter** is proprietary institutional software developed within the **GEPAR Research Group** at **Universidad de Antioquia (UdeA)** *(software copyright registration in progress)*. This showcase repository documents the software architecture, sensor-fusion methodology, hardware integration, and my contributions as co-developer without exposing proprietary source code, binaries, or confidential industrial partner documents.

---

## 1. Overview & Industrial Motivation
Manual dimensional inspection of clearances, gaps, and linear tolerances on assembly lines is slow, operator-dependent, and difficult to trace digitally.

**Visual Meter** is a native **Android (Kotlin)** engineering application that fuses **real-time computer vision (OpenCV 4.10.0 + CameraX)** with **solid-state laser telemetry (YDLidar GS2 over USB-OTG)** and **inertial tilt sensing** to perform contactless dimensional measurements with instant OK/NOK conformity verification and automated shift traceability.

---

## 2. Software & Sensor-Fusion Architecture

To prevent UI freezes (*ANR*) during continuous high-rate serial and image processing, the architecture enforces strict decoupling between the **Main UI Thread (30/60 FPS)** and **background processing workers**:

```mermaid
flowchart TD
    A["CameraX Live Stream"] --> B["FrameAnalyzer Backend<br/>ExecutorService at 10 Hz"]
    B --> C["OpenCV 4.10.0 Pipeline<br/>CLAHE + Gaussian + 1D Sobel Projection"]
    D["YDLidar GS2 via USB-OTG<br/>Dedicated Thread at 921,600 bps"] -->|"Center Distance @Volatile"| E["3D Geometric & Pinhole Model<br/>offsetX/Y/Z + Tilt Compensation"]
    F["Android IMU<br/>TYPE_GRAVITY Sensor"] --> E
    C --> E
    E -->|"Metric Output cm / mm"| G["Reactive UI Main Thread<br/>Simple Traffic-Light & Advanced Polar Radar"]
    G --> H["Shift Traceability Export<br/>Multi-Sheet Excel .xls Reports"]
```

### Core Engineering Capabilities
- **Computer Vision Engine (`10 Hz`):** Adaptive **CLAHE** equalization, Gaussian smoothing, 1D horizontal **Sobel** gradient projection, and dynamic thresholding for robust edge detection under shop-floor lighting.
- **Multi-Sensor Calibration & Optical Metrology:** Combines USB-OTG **YDLidar GS2** range packets (`921,600 bps`) with Android gravity-vector tilt correction and 3D camera-to-LiDAR offset compensation (`offsetX`, `offsetY`, `offsetZ`) inside a **Pinhole** camera model converting pixel spans directly into millimeters/centimeters.
- **Dual Operational Roles:**
  - **Operator Mode (*Simple View*):** Guided measurement workflow with animated alignment ring and instant conformity traffic-light feedback.
  - **Administrator Mode (*Advanced View*):** Live polar LiDAR radar visualization, tolerance configuration, and parameter tuning.
- **Automated Quality Traceability:** Exports structured multi-sheet Microsoft Excel-compatible (`.xls`) inspection logs at shift closure.

---

## 3. Prototype & Interface Showcase

| Hardware Prototype (Android + YDLidar GS2) | Guided Inspection Session |
| :---: | :---: |
| ![Hardware Prototype](media/hardware_prototype.jpg) | ![Guided Measurement](media/ui_measurement_guide.png) |

| Real-Time Conformity Verdict (OK/NOK) | Advanced View — Polar LiDAR Radar |
| :---: | :---: |
| ![Conformity Result](media/ui_conformity_result.png) | ![Polar LiDAR Radar](media/ui_lidar_polar_radar.png) |

---

## 4. My Role & Contributions
- Contributed to the **computer vision pipeline (OpenCV)**, **YDLidar GS2 serial telemetry integration**, and **Android Kotlin architecture** within the GEPAR team.
- Participated in hardware-software integration, metrology validation, technical/user manual authoring (LaTeX), and pitch/poster delivery at **Renault Transformation Day 2026**.

---

## 5. Project Director, Team & Institutional Affiliation

**Project Director**
- **Prof. David Fernández** — Project Director & Coordinator of the GEPAR Research Group (Universidad de Antioquia)

**Development Team (GEPAR — Universidad de Antioquia)**
- **Santiago Castaño Loaiza** — Electronic Engineering ([@santiagoLoaiza10](https://github.com/santiagoLoaiza10))
- **Juan Carlos Murillo Florez** — Telecommunications Engineering
- **Jhonatan David Caamaño** — Mechanical Engineering

*Developed at the **GEPAR Research Group**, Faculty of Engineering, **Universidad de Antioquia (UdeA)**, Medellín, Colombia.*
