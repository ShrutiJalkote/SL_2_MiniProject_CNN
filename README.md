# 🚗 Car Object Detection using CNN (ResNet50)

## 📌 Project Overview

This project focuses on detecting the presence of cars in images using a **Convolutional Neural Network (CNN)** with **Transfer Learning (ResNet50)**.

The original dataset was designed for object detection with bounding box annotations. However, for this project, it was transformed into a **binary classification problem (Car vs No-Car)** to analyze CNN performance and compare different optimization algorithms.

---

## 🎯 Objectives

* Convert object detection dataset into classification dataset
* Implement CNN using **ResNet50 architecture**
* Apply **Transfer Learning**
* Compare performance of different optimizers:

  * Adam
  * SGD
  * RMSprop
* Evaluate model using accuracy and visualization techniques

---

## 📂 Dataset

* Source: Kaggle Car Object Detection Dataset
* Contains:

  * Training Images
  * Testing Images
  * Bounding Box Annotations (CSV file)
 
 Dataset

The dataset used in this project is available at:

🔗 Kaggle Dataset: https://www.kaggle.com/datasets/sshikamaru/car-object-detection

📌 Note:

Due to large file size, the dataset is not included in this repository.
Please download it from the above link and place it in the required directory before running the project.

### 🔄 Dataset Transformation

* Images with cars → labeled as **Car (1)**
* Additional images (from CIFAR-10) → labeled as **No Car (0)**

### 📁 Final Dataset Structure

```
car_classification/
   train/
      car/
      no_car/
   test/
      car/
      no_car/
```

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib
* Google Colab

---

## 🧠 Model Architecture

* Pre-trained **ResNet50** (ImageNet weights)
* Frozen base layers for feature extraction
* Custom classification head:

  * Flatten Layer
  * Dense Layer (ReLU)
  * Dropout Layer
  * Output Layer (Sigmoid)

---

## ⚙️ Training Details

* Image Size: 224 × 224
* Batch Size: 32
* Epochs: 5–10
* Loss Function: Binary Crossentropy

### 🔁 Optimizers Compared

| Optimizer | Description                              |
| --------- | ---------------------------------------- |
| Adam      | Adaptive learning rate, fast convergence |
| SGD       | Stable but slower learning               |
| RMSprop   | Good for image-based tasks               |

---

## 📊 Results

### 📈 Accuracy Comparison

* Adam: Highest accuracy (~90–95%)
* RMSprop: Moderate performance
* SGD: Lower but stable

### 📉 Visualization

* Training & Validation Accuracy Graphs
* Loss Curves
* Confusion Matrix

---

## 🧪 Output Demonstration

* Image-based prediction:

  * Displays input image
  * Shows predicted label (Car / No Car)
* Example:

  * Car Detected 🚗
  * No Car ❌

---

## 🚀 How to Run the Project

1. Open Google Colab
2. Mount Google Drive
3. Upload dataset into Drive
4. Run all cells step-by-step:

   * Data preprocessing
   * Dataset conversion
   * Model training
   * Evaluation
5. Test using custom images

---

## ⚠️ Limitations

* This is a classification model, not full object detection
* Does not provide bounding box locations
* Performance depends on dataset balance

---

## 🧠 Conclusion

This project demonstrates how deep learning and transfer learning can be used effectively for image classification tasks. The comparison of optimizers highlights the importance of choosing the right optimization algorithm for achieving better performance.

---

## 👩‍💻 Author

Shruti Sagar Jalkote
Bachelor of Engineering (AI & Data Science)

---

## 📌 Note

This project is developed for academic and learning purposes as part of coursework and practical implementation of deep learning concepts.
