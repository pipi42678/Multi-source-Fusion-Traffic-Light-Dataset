# 🚦 Multi-source Fusion Traffic Light Dataset (MFTL)

## 📌 Overview
This repository provides a comprehensive data processing pipeline and a unified label mapping system for a **Multi-source Fusion Traffic Light Dataset**. 
By integrating 12+ heterogeneous open-source datasets (covering China, Europe, and the US).
We also resolve the semantic conflicts between "bright-background/dark-pattern" and "dark-background/bright-pattern", which is because of the differences between German arrow lights and others.

*Note: This repository **DOES NOT** host the raw copyrighted images of third-party datasets. We provide the **data cleaning, label mapping, and format conversion scripts**.*

## 🛠️ Key Features
*   **Cross-Domain Compatibility**: Handles both Chinese national standard (glowing arrows) and European/US styles.
*   **Shape-State Decoupling**: Pre-processed specifically for dual-network architectures (YOLO for shape, CNN for color).
*   **Auto-Masking Pipeline**: Built-in OpenCV scripts to automatically blur license plates and pedestrian faces to ensure privacy compliance.
*   **Class Mapping Dictionary**: A fully unified mapping system for 10 core shapes and 3 core states (Red, Green, Yellow).

## 📂 Dataset Structure
The pipeline will generate two decoupled datasets:
1. `YOLO_Shape_Detection`: Contains images and bounding boxes labeled with 10 shape classes (e.g., `circle`, `arrow_left`, `pedestrian`).
2. `CNN_State_Classification`: Contains 64x64 cropped ROI images sorted into `train`, `val`, `test` folders with `red`, `green`, and `yellow` subfolders.

## ⚙️ Supported Datasets
- SCIs (Jilin University)
- S²TLD (SJTU)
- TTTL (Tsinghua-Tencent)
- CCF BDCI
- PTL (Shanghai Pedestrian)
- ATLAS
- Night-TL
- DualCam
- DTLD (Germany)
- BSTLD (USA)
- LISA (USA)
- *(and more...)*

## ⚠️ License & Disclaimer
This project is intended for **academic research purposes only**. All raw images belong to their respective original authors. Users must download the original datasets from their official sources and strictly comply with the original licenses. 
This project is intended for **academic research purposes only**. All raw images belong to their respective original authors. Users must download the original datasets from their official sources and strictly comply with the original licenses. 
