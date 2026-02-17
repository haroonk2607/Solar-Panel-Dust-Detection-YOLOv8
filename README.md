# Solar-Panel-Dust-Detection-YOLOv8
AI based system to detect dust on solar panels.
#  Solar Panel Dust Detection System using YOLOv8

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![YOLOv8](https://img.shields.io/badge/YOLO-v8-green)
![Computer Vision](https://img.shields.io/badge/Computer-Vision-orange)

##  Project Overview
Accumulation of dust on solar panels can reduce energy efficiency by up to **25-30%**. Manual inspection is time-consuming and labor-intensive. 

This project utilizes **Computer Vision (YOLOv8)** to automatically detect and classify solar panels as **'Clean'** or **'Dusty'**. This system can be integrated with autonomous cleaning robots or drones for targeted maintenance.

##  Features
*   **Object Detection:** Identifies solar panels in images/video frames.
*   **Classification:** Classifies panels into `Clean` vs `Dusty`.
*   **High Accuracy:** Achieved an **mAP@50 of ~82.8%** on a custom dataset.
*   **Robustness:** Trained with data augmentation (flip, rotation, brightness) to handle various lighting conditions.

##  Tech Stack
*   **Model:** YOLOv8 (Ultralytics)
*   **Language:** Python
*   **Platform:** Google Colab (GPU Training)
*   **Data Annotation:** Roboflow
*   **Libraries:** OpenCV, Pandas, Matplotlib

## 📊 Dataset & Training
*   **Original Data:** Collected ~25 images manually.
*   **Augmentation:** Enhanced to **160+ images** using Roboflow (Rotation +/- 15°, Horizontal Flip, Brightness Adjustments).
*   **Epochs:** Trained for 50 Epochs.
*   **Results:**
    *   Precision: ~96%
    *   mAP@50: ~82.8%

##  Results
*(Upload a screenshot of your result here later)*
> The model successfully detects dust patterns on panels, distinguishing them from clean surfaces even in varying lighting.

##  How to Run
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/haroonk2607/Solar-Dust-Detection.git
    cd Solar-Dust-Detection
    ```
2.  **Install Dependencies:**
    ```bash
    pip install ultralytics opencv-python
    ```
3.  **Run Prediction:**
    ```python
    from ultralytics import YOLO
    model = YOLO('best.pt')
    model.predict(source='path/to/image.jpg', show=True)
    ```

##  Future Scope
*   Integration with **Drone Footage** for aerial inspection.
*   Real-time detection on **Raspberry Pi** for edge deployment.
*   Expanding dataset to include **Bird Droppings** and **Cracks**.

---
**Author:** [Muhammad Haroon Khan](https://linkedin.com/in/muhammad-haroon-khan-aa30502a2/)
