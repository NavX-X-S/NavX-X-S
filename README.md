# Bartłomiej Górczyński

**M.Sc. Eng. in Automation and Robotics** | Białystok, Poland  
Python · Computer Vision · Embedded Systems · Robotics & Simulation

---

## Featured Projects

### 1. Facial Expression Recognition under Occlusions & Visual Degradations
*M.Sc. Thesis Project — Faculty of Electrical Engineering, ZUT Szczecin (2026)*

An end-to-end computer vision research and deployment pipeline analyzing how deep learning models handle **partial facial occlusions and image degradations**, paired with a real-time **FastAPI + WebSocket** web application comparing a baseline **ResNet-50** against a spatially attended **Attention-ResNet-50**.

- **Stack:** `Python`, `PyTorch`, `OpenCV`, `CUDA`, `FastAPI`, `WebSocket`, `Grad-CAM`, `HTML/CSS/JS`
- **Benchmark:** 9 corruption / occlusion types × 5 severity levels across **FER-2013** (35,887 images), **RAF-DB**, and **CK+**
- **Key Results (FER-2013 test set, `n = 7,178`):**
  - `Attention-ResNet-50` lowers mean Corruption Error (**mCE**) to **0.9163** (`-8.4%` vs ResNet-50 baseline `1.0000`; Relative mCE `0.9043`)
  - Lower-face mask occlusion accuracy improved from **33.35%** → **47.60%** (`+14.25 pp`)
  - Clean test accuracy: **68.18%** (ResNet-50) / **67.92%** (Attention-ResNet-50, Macro F1 `0.6715`)
- **Additional Validation:** RAF-DB `82.42%` / `81.44%` (Macro F1 `0.7468`) · CK+ `91.14%` / `90.18%`

```mermaid
flowchart LR
    A["Browser Client (Live HUD)"] -- "Base64 Frame + Degradation Config (/ws)" --> B["FastAPI WebSocket Server"]
    B --> C["OpenCV Face Detection & ROI Crop"]
    C --> D["Synthetic Occlusion / Degradation Pipeline"]
    D --> E["Dual PyTorch Inference (ResNet-50 vs Attention-ResNet-50)"]
    E -- "JSON Probabilities + Preview" --> A
```

![Emotion robustness under upper vs lower occlusion](assets/fer/emotion_robustness.png)

![Accuracy vs progressive lower-face occlusion](assets/fer/occlusion_percentage_comparison.png)

---

### 2. Interactive VR Simulator of a KUKA KR16 R2010 Industrial Robot
*B.Eng. Thesis Project — Faculty of Electrical Engineering, ZUT Szczecin (2025)*

An interactive Virtual Reality simulator of a **6-axis KUKA KR16 R2010** industrial manipulator built in **Unity (`2022.3.49f1`, URP)** with **SteamVR / OpenXR** (`HTC Vive Pro 2`), featuring custom C# kinematics, a controller-anchored VR HUD, workspace boundary visualization, collision guarding, and pick-and-place gripper physics.

- **Stack:** `C#`, `Unity3D`, `SteamVR`, `OpenXR`, `Blender`
- **Core Features:**
  - 6-DOF kinematics with KUKA KR16 R2010 **D–H parameters**, joint limit clamping, and iterative **CCD / Pseudo-IK** solver
  - World-space VR **Robot Control HUD** with laser-pointer interaction: **JOG Mode** (`A1–A6` sliders & step buttons), **Path Mode** (3D waypoints), and **Workspace Toggle (`WS`)**
  - Dual-lever mechanical gripper (`Physics.OverlapSphere` pick-and-place) and per-link collision guarding

<p align="center">
  <img src="assets/kuka/kuka_demo.gif" alt="KUKA KR16 R2010 VR simulation demo" width="680"/>
</p>

| JOG Mode (`A1–A6` Controls) | Path Mode & Workspace Sphere (`WS`) |
| :---: | :---: |
| ![JOG Mode VR HUD](assets/kuka/kuka_jog_vr.png) | ![Path Mode & Workspace](assets/kuka/kuka_path_workspace.png) |

---

## Technical Skills

- **Languages:** Python, C/C++, C#, SQL (basics)
- **AI / Vision:** PyTorch, OpenCV, CUDA, Scikit-Learn, NumPy, Pandas, Matplotlib, Grad-CAM
- **Web & Tools:** FastAPI, WebSocket, Git, Linux, Windows, MATLAB / Simulink
- **Hardware & Automation:** Raspberry Pi, ESP32 / Arduino (PlatformIO), GPIO / I2C / UART / SPI, PLC basics (Siemens TIA Portal, B&R Automation Studio – ST), Unity3D, Blender

---

## Contact

- **Email:** Bartu6656@gmail.com
- **Location:** Białystok, Poland
