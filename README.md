## 🎯 Project Overview

This project implements a **Convolutional Neural Network (CNN)** to detect whether a person is wearing a face mask or not.  
It was built as a practical computer vision project (personal/academic) using transfer learning concepts and classic CNN architecture.

Main goals:
- High classification accuracy
- Good generalization on real-world images
- Simple inference for future real-time use (webcam, mobile...)

## 📊 Dataset

- **Source**: [Face Mask 12k Images Dataset – Kaggle](https://www.kaggle.com/datasets/ashishjangra27/face-mask-12k-images-dataset)
- **Total images**: ~12,000
- **Classes**: 2 (WithMask / WithoutMask)
- **Split**: Train / Validation / Test
- **Image size used**: 228×228 (after resize)

## 🛠️ Technologies & Tools

- Python
- TensorFlow / Keras
- OpenCV (for future real-time inference)
- Matplotlib & Seaborn (visualization)
- Google Colab / Kaggle Notebook (training environment)

## 📈 Model & Results

- **Architecture**: Custom CNN (Convolutional layers + Pooling + Dense)
- **Data Augmentation**: Applied (rotation, flip, zoom, etc.)
- **Training**: GPU accelerated (Colab T4)
- **Evaluation**: Accuracy, Precision, Recall, Confusion Matrix

*(Add your final accuracy here when you know it — example: ~94–97% is common on this dataset)*

### Sample Predictions

*(Put 2–4 prediction examples here)*

## 🚀 Quick Start

```bash
# 1. Clone repository
git clone https://github.com/YOUR-USERNAME/Face-Mask-Detection-CNN.git
cd Face-Mask-Detection-CNN

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download dataset from Kaggle:
# https://www.kaggle.com/datasets/ashishjangra27/face-mask-12k-images-dataset

# 4. Run the notebook
jupyter notebook Face_Mask_Detection.ipynb
