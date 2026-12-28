<div align="center">

# Trash Selector — Edge-Assisted AI Waste Classification System

**Real-time computer vision waste classifier aligned with Colombian Resolution 2184 of 2019**  
*Developed at the GEPAR Research Group — Universidad de Antioquia (UdeA)*

![Python](https://img.shields.io/badge/python-%233670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-%2341CD52.svg?style=for-the-badge&logo=qt&logoColor=white)
![CanMV K230](https://img.shields.io/badge/CanMV_K230-Edge_Camera-%232E7D32.svg?style=for-the-badge)
![DNDA Registered](https://img.shields.io/badge/IP-DNDA_Registered_Software-%231B5E20.svg?style=for-the-badge)

</div>

> **Intellectual Property Notice:** Both **Trash Selector Kids** (*DNDA Filing No. `1-2026-237448`*, filed Dec 4, 2026) and **Trash Training Studio** (*DNDA Filing No. `1-2026-211307`*, filed Oct 29, 2026) are registered under *Registro de Soporte Lógico – Software* (**DNDA**, Colombia) by **Universidad de Antioquia (GEPAR Research Group)**. This showcase repository documents the system architecture, engineering trade-offs, quantitative benchmarks, and my contributions as co-developer without publishing proprietary source code, trained weights, or datasets.

---

## 1. Problem Statement
Improper waste sorting at the point of disposal remains one of the biggest bottlenecks in urban recycling. Under Colombian **Resolution 2184 of 2019**, citizens must separate solid waste into three standardized bins:

| Bin Color | Category | Examples |
| :--- | :--- | :--- |
| **White Bin** | Recyclables (`Reciclables`) | Clean plastic, cardboard, glass, paper, metals |
| **Green Bin** | Organics (`Organicos`) | Food scraps, fruit peels, biodegradable agricultural waste |
| **Black Bin** | Non-Recyclables (`No_Aprovechables`) | Contaminated paper/wrappers, tissues, metallized films |

**Trash Selector** guides users in real time by capturing the waste item on a controlled lime-green chroma station, running deep-learning inference, and providing clear visual and voice guidance on the right bin—while continuously collecting labeled feedback through an Active Learning loop.

---

## 2. System Architecture & Key Engineering Trade-Off

Early prototypes compiled the MobileNetV2 model down to an **INT8 `.kmodel`** running directly on the **CanMV K230 NPU**, which introduced noticeable quantization accuracy degradation on subtle textures and packaging.

To eliminate quantization loss while preserving the embedded camera station, we redesigned the pipeline into a **hybrid Edge-Camera + PC `float32` Inference architecture**:

```mermaid
flowchart LR
    A["CanMV K230 Camera<br/>640x480 RGB565"] --> B["1:1 ROI Crop & Resize<br/>224x224 JPEG (~8 KB)"]
    B -->|"UART Serial 115,200 bps<br/>CMD:FOTO / IMG_START"| C["PyQt5 QThread Worker<br/>Async Serial Receiver"]
    C --> D["PC Inference Engine<br/>MobileNetV2 float32 (~195 ms)"]
    D --> E["Interactive PyQt5 UI<br/>Bin Guidance + Voice Feedback"]
    E -->|"User Confirm / Correct"| F["Active Learning Store<br/>Labeled Real-World Captures"]
```

### Engineering Highlights
- **Zero Quantization Loss:** Offloading inference from INT8 NPU to PC `float32` preserved full model resolution with ~195 ms CPU inference latency.
- **Controlled Acquisition Protocol:** Fixed overhead CanMV K230 capture over a uniform lime-green chroma surface with clean `224x224` square ROI cropping `(80, 0, 480, 480)`.
- **Data-Leakage-Free Splitting:** Validation and test partitions were built from strictly independent capture batches rather than random splits, preventing optimistic leakage.
- **Overfitting Discovery (Fine-Tuning vs. Frozen Backbone):** Benchmarking across 279 completely unseen real-world test/validation images revealed that unfreezing MobileNetV2 layers on limited samples (~270–415/class) overfit to color cues, whereas keeping the ImageNet backbone frozen on a balanced 1,524-image dataset boosted unseen real-world accuracy by **+10.0 percentage points**.
- **Built-in Active Learning:** Users confirm or correct every live prediction directly from the UI, saving clean labeled captures for future retraining cycles.

---

## 3. Quantitative Benchmarks

Evaluation across independent hold-out splits (zero overlap with training batches):

| Model Configuration | Original Hold-Out Test (N=58) | Unseen 2026 Test (N=150) | Unseen 2026 Validation (N=129) |
| :--- | :---: | :---: | :---: |
| MobileNetV2 Fine-Tuned (955 imgs, Jul 2026) | **93.10%** | 74.67% | 86.82% |
| MobileNetV2 Fine-Tuned (1,524 imgs, Dec 2026) | 86.21% | 72.67% | 87.60% |
| MobileNetV2 Frozen Backbone + Head (955 imgs) | 87.93% | 82.67% | 91.47% |
| **MobileNetV2 Frozen Backbone + Head (1,524 balanced imgs — Production)** | 87.93% | **84.67%** *(+10.0%)* | **93.02%** *(NoApr 93% · Org 100% · Rec 86%)* |

---

## 4. User Interface Showcase

| Welcome Screen | Live Scanning (K230 → PC) |
| :---: | :---: |
| ![Welcome UI](media/ui_welcome.png) | ![Scanning UI](media/ui_scanning.png) |

| Classification Result & Voice Guidance | Active Learning Correction Loop |
| :---: | :---: |
| ![Result UI](media/ui_result.png) | ![Correction UI](media/ui_active_learning.png) |

---

## 5. Companion Software: Trash Training Studio
As part of the **Trash Selector** ecosystem, our team also developed **Trash Training Studio** (*Software Generador de Modelos de IA para Clasificación de Residuos*), a dedicated desktop application that streamlines dataset preparation and custom AI model training for waste classification without requiring manual scripting.

- **Intellectual Property Filing:** Official Software Copyright Registration (**DNDA — Dirección Nacional de Derecho de Autor**, Colombia)
- **Filing Number (*Radicado No.*):** `1-2026-211307` *(filed October 29, 2026)*
- **Classification:** *Registro de Soporte Lógico – Software*
- **Institutional Holder:** **Universidad de Antioquia**

---

## 6. My Role & Contributions
- Designed and implemented the **CanMV K230 camera-only UART firmware** and the **PC `float32` TensorFlow/Keras inference engine**.
- Built the asynchronous **PyQt5 `QThread` serial communication protocol** (`CMD:FOTO`, framed binary JPEG transfer, Active Learning local persistence).
- Engineered leakage-free dataset partitions, GPU training pipelines, and generalization benchmarks comparing fine-tuned vs. frozen-backbone MobileNetV2 models.
- Co-authored the technical documentation, IEEE-format research report, user/technical manuals, and software deliverables for **Trash Selector** and **Trash Training Studio** within **GEPAR — Universidad de Antioquia**.

---

## 7. Project Directors, Team & Institutional Affiliation

**Project Directors**
- **Prof. David Fernández** — Project Director & Coordinator of the GEPAR Research Group (Universidad de Antioquia)
- **Prof. Ricardo Moreno** — Project Director (Mechanical Engineering, Universidad de Antioquia)

**Development Team (GEPAR — Universidad de Antioquia)**
- **Santiago Castaño Loaiza** — Electronic Engineering ([@santiagoLoaiza10](https://github.com/santiagoLoaiza10))
- **Juan José Balvin Torres** — Telecommunications Engineering ([@juan-balvin](https://github.com/juan-balvin))
- **Juan Carlos Murillo Florez** — Telecommunications Engineering
- **Jhonatan David Caamaño** — Mechanical Engineering

*Developed at the **GEPAR Research Group**, Faculty of Engineering, **Universidad de Antioquia (UdeA)**, Medellín, Colombia.*
