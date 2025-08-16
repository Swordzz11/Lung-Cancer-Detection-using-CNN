# Lung & Colon Cancer Detection using Transfer Learning

This project uses **Transfer Learning** to classify histopathological images from the [Lung and Colon Cancer Histopathological Images (LC25000)](https://www.kaggle.com/datasets/andrewmvd/lung-and-colon-cancer-histopathological-images/data) dataset. The model can distinguish between multiple tissue types including benign and malignant lung and colon samples.

## 📂 Dataset
- **Source:** [Kaggle - LC25000](https://www.kaggle.com/datasets/andrewmvd/lung-and-colon-cancer-histopathological-images/data)
- **Images:** 25,000 JPEG images, 768×768 pixels
- **Classes:**  
  - Colon adenocarcinoma  
  - Benign colonic tissue  
  - Lung adenocarcinoma  
  - Lung squamous cell carcinoma  
  - Benign lung tissue  

## 🧠 Model Choice
We use **InceptionResNetV2** for transfer learning because:
- Pretrained on ImageNet → strong feature extraction.
- High accuracy in medical image classification.
- Robust for fine-grained texture and shape detection.

## 🔄 Alternative Models
Other models include **EfficientNet**, **DenseNet**, **ResNet**, **MobileNet**, **Xception**, **MRANet**, and **Vision Transformers**.  
Lightweight options like **MobileNetV3** and **SqueezeNet** suit mobile or edge deployment.

## 🛠 Installation
```bash
pip install notebook tensorflow keras matplotlib numpy pillow
