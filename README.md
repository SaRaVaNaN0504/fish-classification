# 🐟 Fish Species Image Classification

This project focuses on classifying fish species using **Deep Learning** models.  
Multiple CNN-based architectures were trained, compared, and evaluated for accuracy, precision, recall, and F1-score.

---



## 📌 Problem Statement

Fish identification is crucial in biodiversity research, fisheries management, and environmental monitoring.  
Manual classification is **time-consuming** and **prone to human error**.

**Goal:**

Build an automated image classification system that can accurately classify fish species from images using Convolutional Neural Networks (CNNs).

---

## 📂 Dataset

The dataset contains labeled fish images across multiple species.

**Limitations of Dataset:**
- **Class imbalance:** Some species have far more images than others.
- **Image quality variation:** Different lighting, angles, and resolutions.
- **Small dataset size:** Limited training data for deep models.

📦 **Dataset Download Link:** [Google Drive](PUT-YOUR-LINK-HERE) / [Kaggle Dataset](PUT-YOUR-LINK-HERE)

---

## ⚙️ Project Workflow

1. **Data Preprocessing**
   - Image resizing and normalization
   - Train-test split
   - Data augmentation (rotation, flipping, zoom)

2. **Model Selection**
   - Custom CNN
   - VGG16
   - ResNet50
   - MobileNetV2
   - EfficientNetB0

3. **Model Training**
   - Loss: `categorical_crossentropy`
   - Optimizer: `Adam`
   - Early stopping to prevent overfitting

4. **Evaluation**
   - Accuracy
   - Precision
   - Recall
   - F1-Score
   - Confusion Matrix

---

## 🧠 Models Used

| Model           | Parameters | Train Acc | Val Acc | Test Acc |
|----------------|------------|-----------|---------|----------|
| Custom CNN     | ~2M        | 86%       | 86%     | 87%      |
| VGG16          | ~138M      | 73%       | 73%     | 92%      |
| ResNet50       | ~25M       | 19.6%     | 19.6%    | 93%    |
| MobileNetV2    | ~3.4M      | 97%       | 97%     | 89%      |
| EfficientNetB0 | ~5.3M      | 17%       | 17%     | 90%      |



---

## 📊 Results & Observations

- **VGG16 & ResNet50** performed best overall.
- **Custom CNN** had decent performance with fewer parameters.
- **MobileNetV2** had faster inference but slightly lower accuracy.
- Dataset imbalance led to some species being misclassified.
- Transfer learning improved performance significantly.

---

## 📈 Visualizations

<img width="712" height="537" alt="image" src="https://github.com/user-attachments/assets/4cb1c190-0781-4732-8f0a-a506d0b56582" />


### Confusion Matrix Example

<img width="637" height="571" alt="image" src="https://github.com/user-attachments/assets/e3969834-2214-4eb5-81b4-de53ff63b754" />

<img width="615" height="561" alt="image" src="https://github.com/user-attachments/assets/e8fed140-e90a-42c6-891d-50548cf8657b" />

(Generated for each model to see class-wise performance)

### Accuracy & Loss Curves
- Shows training vs. validation trends
- x<img width="607" height="283" alt="image" src="https://github.com/user-attachments/assets/291ed8f8-3f94-4a55-a411-6cbc8bc9f141" />

---

## 📦 Files in This Repository

- `fish-img-classification-full.ipynb` — Main Jupyter Notebook
- `fish_vgg16_classification_report.xlsx` — VGG16 metrics
- `fish_resnet50_classification_report.xlsx` — ResNet50 metrics
- `fish_mobilenetv2_classification_report.xlsx` — MobileNetV2 metrics
- `fish_efficientnetb0_classification_report.xlsx` — EfficientNetB0 metrics
- `fish_custom_cnn_classification_report.xlsx` — Custom CNN metrics
- `models_summary.xlsx` — Architecture details of all models
- `model_comparison.xlsx` — Side-by-side performance comparison

---

## 🚀 How to Run

1. **Clone this repo:**
   ```bash
   git clone https://github.com/SaRaVaNaN0504/fish-classification.git
   cd fish-classification

2. **Install dependencies:**
   pip install -r requirements.txt

3. **Download the dataset**
4. **Run the notebook**
   jupyter notebook fish-img-classification-full.ipynb
---
   
##  Future Improvements
#### Use larger dataset with balanced classes

#### Try Ensemble Learning for better accuracy

#### Deploy model as a web app using Streamlit or Flask

---


#### Author: Saravanan
#### Contact: saro.05.11.04@gmail.com
#### GitHub: https://github.com/SaRaVaNaN0504/

