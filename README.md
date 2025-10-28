### DEEP-LEARNING-Traffic-Sign-Recognition-
This project aims to build a **Deep Learning-based Traffic Sign Recognition System using a Convolutional Neural Network (CNN).   The model automatically identifies and classifies traffic signs from images, which is an essential step toward autonomous driving and road safety applications.

### 🚦 Traffic Sign Recognition using Convolutional Neural Network (CNN)

# 📘 Project Overview
This project aims to build a **Deep Learning-based Traffic Sign Recognition System** using a **Convolutional Neural Network (CNN)**.  
The model automatically identifies and classifies traffic signs from images, which is an essential step toward autonomous driving and road safety applications.

The model is trained on the **German Traffic Sign Recognition Benchmark (GTSRB)** dataset and achieves high accuracy on both validation and test data.

---

## 🧠 Objectives
- To develop a CNN-based model that can classify 43 types of traffic signs.
- To preprocess and augment image data for better generalization.
- To evaluate the model’s performance using validation and test sets.
- To test the trained model on real-world images.

---

## 🧩 Dataset
- **Dataset Name:** German Traffic Sign Recognition Benchmark (GTSRB)
- **Source:** [GTSRB Official Site](https://benchmark.ini.rub.de/gtsrb_dataset.html) or [Kaggle Preprocessed Version](https://www.kaggle.com/datasets/valentynsichkar/traffic-signs-preprocessed)
- **Number of Classes:** 43
- **Total Images:** ~39,000
- **Image Size (after preprocessing):** 30 × 30 pixels

---

## ⚙️ Technologies Used
- **Python 3**
- **TensorFlow / Keras**
- **NumPy**
- **Matplotlib**
- **OpenCV**
- **scikit-learn**
- **Google Colab** (for GPU-based training)

---

## 🧱 Model Architecture
| Layer Type | Parameters | Activation | Output Shape |
|-------------|-------------|-------------|---------------|
| Conv2D | 32 filters, 5×5 kernel | ReLU | (30, 30, 32) |
| MaxPooling2D | 2×2 | — | (15, 15, 32) |
| Conv2D | 64 filters, 5×5 kernel | ReLU | (15, 15, 64) |
| MaxPooling2D | 2×2 | — | (7, 7, 64) |
| Conv2D | 128 filters, 3×3 kernel | ReLU | (7, 7, 128) |
| MaxPooling2D | 2×2 | — | (3, 3, 128) |
| Flatten | — | — | 1152 |
| Dense | 128 neurons | ReLU | 128 |
| Dropout | 0.5 | — | 128 |
| Dense | 43 neurons | Softmax | 43 |

---

## 🚀 Training Details
- **Optimizer:** Adam  
- **Loss Function:** Categorical Crossentropy  
- **Batch Size:** 64  
- **Epochs:** 15  
- **Validation Split:** 20%  

**Data Augmentation:**  
- Rotation Range: 10°  
- Zoom Range: 10%  
- Width/Height Shift: 10%  

---

## 📊 Results

| Metric | Accuracy |
|---------|-----------|
| Training Accuracy | 97.36% |
| Validation Accuracy | 98.92% |
| Test Accuracy | 95.17% |

### 🔍 Confusion Matrix
Most predictions fall on the diagonal, showing strong performance across nearly all classes.

### 🧪 Example Prediction
An uploaded image (`test1.jpg`) was correctly classified as:
> **Class ID 12 → "Priority Road"**

---

## 📈 Model Performance Visualization
The training and validation accuracy curves show a steady increase and remain close to each other, indicating excellent generalization and minimal overfitting.

---

## 💾 How to Use
1. Open the project in **Google Colab**.
2. Upload the `traffic-signs-preprocessed.zip` dataset.
3. Run the provided code cells step by step.
4. Train the CNN model and visualize performance.
5. Upload any traffic sign image (`.jpg`, `.png`) to test the trained model.

---

## 📚 Future Enhancements
- Implement real-time traffic sign detection using OpenCV and a webcam.
- Use transfer learning with models like **ResNet** or **MobileNetV2** for even higher accuracy.
- Convert the trained model to **TensorFlow Lite** for mobile deployment.

---

## 🧾 Conclusion
This project successfully demonstrates the application of **Deep Learning (CNNs)** for image classification in real-world scenarios.  
The model achieves **over 95% accuracy** on unseen test data and can be integrated into intelligent transportation systems to enhance driver assistance and road safety.

---

## 👨‍💻 Author
**Adarsh Kumar Hany**  
Project guided and implemented interactively using Google Colab with TensorFlow.
