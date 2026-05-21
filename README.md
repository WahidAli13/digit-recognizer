
# Handwritten Digit Recognition (Kaggle Digit Recognizer)

# Introduction

Handwritten digit recognition is a classic challenge in **Computer Vision** and **Machine Learning**.
It focuses on identifying digits (0–9) from images of handwritten numbers.
Applications include:

* Postal code recognition
* Bank check processing
* Digitizing handwritten forms
* OCR (Optical Character Recognition)

In this project, I used the **Kaggle Digit Recognizer dataset** (based on MNIST) to compare different models from traditional ML algorithms to Deep Learning approaches and evaluate their performance.

---

# Problem Statement

The task is to build a model that can **classify handwritten digits (0–9)** with high accuracy.

This involves:

1. Preprocessing image data.
2. Training and comparing multiple models.
3. Identifying challenges (e.g., limited feature extraction in ML).
4. Improving accuracy with Deep Learning (CNN).

---

# Models Implemented

1. **Machine Learning Models**

   * Logistic Regression
   * Random Forest
   * Support Vector Machine (SVM)
   
 These provided baseline performance but struggled with complex variations in handwriting.

2. **Artificial Neural Network (ANN)**

   * A simple feedforward network improved accuracy compared to ML.
   * However, it lacked feature extraction from pixel patterns.

3. **Convolutional Neural Network (CNN)**

   * Final and most powerful model.
   * Automatically extracts spatial features.
   * Achieved the highest accuracy among all tested models.

---

## 📊 Results & Comparison

| Model                 | Accuracy (Approx.) |
| --------------------- | ------------------ |
| Logistic Regression   | \~92%              |
| Random Forest         | \~95%              |
| SVM                   | \~94%              |
| ANN                   | \~97%              |
| **CNN (Final Model)** | **> 99%**          |

 CNN clearly outperformed other models.

---

#  Visualizations

* Training vs Validation Accuracy & Loss curves.
* Confusion Matrix for CNN predictions.
* Comparison table for ML vs ANN vs CNN.

---


## 💾 Model Saving

I save the trained **CNN** model for reuse:

```python
cnn.save("cnn_digit_recognizer.h5")
```



---


## Requirements

- numpy  
- pandas  
- matplotlib  
- scikit-learn  
- tensorflow  


## 🚀 How to Run

1. Clone this repository.
2. Install required libraries:

   ```bash
   pip install -r requirements.txt
   ```
3. Run the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```
4. Open `digit_recognizer.ipynb` and execute step by step.

---
## 📂 Project Structure
```
digit-recognizer/
│── digit_recognizer.ipynb    # Jupyter Notebook with full workflow
│── README.md                 # Project documentation
│── requirements.txt          # List of dependencies
│── cnn_digit_recognizer.h5   # Saved best model (CNN)
│── results/                  # Saved plots (PNG images)
    ├── training_curve.png
    ├── confusion_matrix.png
    └── model_comparison.png
```

digit-recognizer/
│── digit_recognizer.ipynb # Jupyter Notebook with full workflow
│── README.md # Project documentation
│── requirements.txt # List of dependencies
│── cnn_digit_recognizer.h5 # Saved best model (CNN)


# Conclusion
- ✅ ML models provide good baseline accuracy.  
- ✅ ANN improves performance but lacks spatial feature learning.  
- ✅ CNN achieves **state-of-the-art accuracy (>99%)** by learning complex handwriting patterns.  


This project demonstrates my ability to:
✔ Work with real-world datasets (Kaggle).
✔ Apply ML and DL models.
✔ Compare results systematically.
✔ Build a professional pipeline for digit recognition.

---
## Dataset
The dataset is available on Kaggle:  
👉 [Digit Recognizer (Kaggle Competition)](https://www.kaggle.com/c/digit-recognizer)

## 🔮 Future Work
- Experiment with deeper CNN architectures (ResNet, VGG).  
- Hyperparameter tuning for further accuracy improvements.  
- Deploy model as a web app using Flask/Streamlit.  


✨ **Author:** Wahid Ali
📧 Email: pakpakarmy3@gmail.com
🔗 LinkedIn: https://www.linkedin.com/in/wahid-ali-85a67037b?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BH%2F6mJv%2BeRmGclYnRKdC%2B7g%3D%3D




## 📊 Results Visualization

### Training Curves
![Training Curves](results/training_curve.png)

### Confusion Matrix
![Confusion Matrix](results/confusion_matrix.png)

### Model Comparison
![Model Comparison](results/model_comparison.png)
