# MedVQA-on-ECG

# **ECG-MedVQA**

## **ECG-based Medical Visual Question Answering using Deep Learning**

This repository contains the implementation of an ECG-based **Medical Visual Question Answering (Med-VQA)** system developed for the **WOA7015 Advanced Machine Learning** alternative assignment at **Universiti Malaya**.

The project extends traditional ECG image classification by integrating **vision–language models** that can answer **natural-language clinical questions** about ECG images, supporting both **closed-ended (yes/no)** and **open-ended** diagnostic queries.

---

## **Project Overview**

Electrocardiograms (ECGs) are widely used for cardiac diagnosis, but conventional deep learning models typically produce only fixed class labels. This project investigates whether **Medical Visual Question Answering (Med-VQA)** can improve **interpretability and interactivity** in automated ECG analysis.

The study compares:

* A **CNN-based ECG image classification baseline** (ResNet18)
* A **baseline Med-VQA model** using simple vision–language fusion
* An **improved Med-VQA model** using a transformer-based text encoder with **cross-attention fusion**

---

## **Dataset**

* **MIT-BIH Arrhythmia Dataset** (Kaggle)
  [https://www.kaggle.com/datasets/shayanfazeli/heartbeat](https://www.kaggle.com/datasets/shayanfazeli/heartbeat)

* **Heartbeat Classes**:

  * Normal beat (N)
  * Supraventricular ectopic beat (S)
  * Ventricular ectopic beat (V)
  * Fusion beat (F)
  * Unknown / Unclassifiable beat (Q)

* **Preprocessing**:

  * 1D ECG signals converted into 2D waveform images
  * Balanced sampling across heartbeat classes
  * Images resized to 224×224 and normalized using ImageNet statistics

---

## **Med-VQA Dataset Construction**

Each ECG image is paired with multiple clinically motivated question–answer pairs:

* **Closed-ended questions** (yes/no)
* **Open-ended questions** (heartbeat category)

**Total ECG images**: 8,641
**Total VQA samples**: 43,205
**Answer vocabulary size**: 7 (5 heartbeat classes + yes/no)

---

## **Models Implemented**

### 1️⃣ CNN Baseline

* ResNet18 pretrained on ImageNet
* Image-only ECG classification
* Class-weighted cross-entropy loss

### 2️⃣ Med-VQA Baseline

* ResNet18 image encoder
* Word embedding + mean pooling text encoder
* Feature fusion using concatenation

### 3️⃣ Improved Med-VQA (VLM-style)

* Transformer-based text encoder
* Cross-attention between question tokens and ECG image features
* Image-level train/validation/test split (no data leakage)

---

## **Results Summary**

| Model                   | Evaluation Split            | Accuracy |
| ----------------------- | --------------------------- | -------- |
| CNN Baseline (ResNet18) | Image-level (Validation)    | 92.89%   |
| Med-VQA Baseline        | Question-level (Validation) | 99.66%   |
| Improved Med-VQA        | Image-level (Test)          | 95.53%   |

* **Yes/No Question Accuracy**: 96.81%
* **Open-ended Question Accuracy**: 93.60%

---

## **How to Run**

1. Clone the repository:

```bash
git clone https://github.com/NehaCh11/ECG-MedVQA.git
cd ECG-MedVQA
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the notebook:

* Open `WOA7015_Alternative_Assignment.ipynb`
* Execute cells sequentially

> **Note**: ECG images are generated from raw ECG signals during execution.

---

## **Requirements**

Main libraries used:

* Python 3.x
* PyTorch
* Torchvision
* NumPy
* Pandas
* scikit-learn
* matplotlib


---

## **Author**

**Neha Chaudhary**
WOA7015 Advanced Machine Learning
Universiti Malaya

---

## **License**

This project is intended for **academic use only**.

---

