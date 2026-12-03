<div align="center">

# Hey, I'm The Code Guy 👋
### Computer Vision & Deep Learning Engineer | Building Trustworthy, Edge-Ready AI Systems

**Focus:** `Computer Vision` • `Edge AI` • `OOD Detection & AI Safety` • `Multimodal AI`  
**Contact:** [thecodeguy34@gmail.com](mailto:thecodeguy34@gmail.com)

</div>

---

### About Me
I'm a Computer Science graduate working on **Computer Vision**, **Deep Learning**, and **Edge AI** systems. I enjoy building practical models that don't just score well on clean lab datasets, but stay reliable when tested on messy, real-world images.

---

### Featured Project: [AgriLens Pro](https://github.com)
For my final year project, I built **AgriLens Pro**, a two-stage tomato leaf disease diagnosis pipeline designed to reduce false-positive predictions in agricultural AI:

* **Stage 1 — Tomato Leaf Gate (`MobileNetV2`):** Filters out non-tomato leaves, other crops (potato, bell pepper, cassava, apple, corn, grape), and random background scenes before classification. Trained on **28,084** MD5-deduplicated images across 6 datasets, reaching **98.29% validation accuracy (0.9967 AUC)** and rejecting **90.2%–100%** of non-tomato inputs.
* **Stage 2 — 10-Class Disease Classifier (`MobileNetV2`):** Classifies 9 tomato leaf diseases plus healthy leaves across **23,269** deduplicated images, using a calibrated confidence threshold (`0.60`) to abstain when an image is too unclear. Reaches **94.7% raw test accuracy** (**96.2% selective accuracy** at **96.4% coverage**) and **93.8% selective accuracy** on real-world `FieldPlant` field crops.
* **Leak-Free Data Pipeline:** Audited every image across `Olazo`, `PlantDoc`, `FieldPlant`, `PlantVillage`, `Intel Scene`, and `Natural Images` with MD5 hashing so zero duplicate images leaked between train, validation, calibration, and test splits.

---

### Tools & Stack

| Area | Technologies |
| :--- | :--- |
| **Deep Learning & Vision** | `Python` `TensorFlow` `Keras` `MobileNetV2` `OpenCV` `Scikit-learn` |
| **Data & Workflow** | `NumPy` `Pandas` `Git` `GitHub` `Google Colab` `Roboflow` |

---

### Research Interests
Focusing on **Computer Vision**, **AI Safety / Out-of-Distribution Detection**, **Multimodal AI**, and **Embodied Edge AI**.
