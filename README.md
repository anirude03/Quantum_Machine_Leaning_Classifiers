# Quantum Machine Learning for Fraud Detection using Variational Quantum Classifiers

##  Project Overview
This project explores the application of **Quantum Machine Learning (QML)** to a real-world **credit card fraud detection** problem. A **Variational Quantum Classifier (VQC)** is designed, trained, and evaluated using a hybrid quantum–classical approach under **Noisy Intermediate-Scale Quantum (NISQ)** constraints.

The goal of the project is **not** to claim quantum advantage over classical models, but to:
- Demonstrate how QML models are built end-to-end
- Analyze their learning capability
- Study their robustness under realistic quantum noise
- Compare their performance with classical machine learning baselines

---

##  Objectives
- Design a hybrid quantum–classical classification pipeline
- Reduce high-dimensional classical data to fit NISQ-era hardware limits
- Implement a Variational Quantum Classifier using Qiskit
- Benchmark quantum performance against classical models
- Analyze robustness under depolarizing noise
- Clearly identify strengths, limitations, and future directions of QML

---
## Repository Structure
```
├── data/
|     ├── card.csv
│     ├── processed_data.joblib
|
├── preprocessing_baseline.ipynb
├── 02_QML.ipynb
│ 
├── Project_details/
│           ├── Detailed_QML_VQC_Fraud_Classification_Report
|           ├── Circuit images
|
├── README.md
└── requirements.txt
```
##  Dataset
- **Task:** Binary classification (Fraud / Non-fraud)
- **Type:** Credit card transaction data
- **Features:** 8 numerical features (reduced to 4 for quantum processing)
- **Challenge:** Highly imbalanced class distribution
- **Metric Priority:** AUC-ROC (preferred over accuracy)

All data is anonymized and contains no personally identifiable information.

---

## 🔍 Data Analysis & Preprocessing
Key preprocessing steps include:
- Data validation and sanity checks
- Feature normalization for stable quantum encoding
- Dimensionality reduction from 8 → 4 features
- Stratified train–test split
- Class balancing applied **only** to training data

These steps ensure the data is compatible with quantum circuits and fairly evaluated.

---

## ⚛️ Quantum Model Design
- **Qubits:** 4
- **Feature Encoding:** `ZZFeatureMap` with full entanglement
- **Variational Ansatz:** `RealAmplitudes`
- **Expressivity Enhancement:** Data re-uploading
- **Measurement:** Computational basis with probabilistic outputs

The circuit design balances expressivity and trainability while respecting NISQ limitations.

---

## 🔄 Training Pipeline
- Hybrid quantum–classical optimization
- Gradient-free optimizers (COBYLA / SPSA)
- Ideal (noise-free) simulation for training
- Live iteration timing and monitoring
- Evaluation using AUC-ROC and accuracy

Due to API and hardware constraints, noisy execution is applied during **evaluation**, not training.

---

## 🔊 Noise Modelling & Robustness
- **Noise Type:** Depolarizing noise
- **Noise Probability:** p = 0.01
- **Backend:** AerSimulator
- **Evaluation:** Clean vs noisy ROC comparison

Results show **graceful degradation**, highlighting the sensitivity of VQCs to NISQ-era noise.

---

## 📊 Comparative Analysis
Classical baselines used:
- Logistic Regression
- Random Forest

Findings:
- Classical models outperform quantum models in absolute performance
- VQC learns meaningful patterns under ideal conditions
- Performance degrades under noise, consistent with current hardware limitations

This comparison provides context and avoids overclaiming quantum advantage.

---

##  Results Summary
| Model | Noise | AUC-ROC |
|------|------|--------|
| Logistic Regression | - | ~0.97 |
| Random Forest | - | ~0.98 |
| VQC (Baseline) | - | ~0.68 |
| VQC (Optimized) | - | ~0.70 |
| VQC (Noisy Evaluation) | ✅ | ~0.50 |

---


---

##  Technologies Used
- Python
- Qiskit
- Qiskit Machine Learning
- Qiskit Aer
- NumPy, Scikit-learn, Matplotlib

---

##  Limitations
- Limited qubit count (4 qubits)
- High sensitivity to noise
- Quantum models do not outperform classical baselines
- Simulator-based evaluation only

---

##  Future Work
- Noise-aware training
- Error mitigation techniques
- Quantum Neural Networks (QNNs)
- Execution on real quantum hardware
- Larger and more diverse datasets

---

##  Conclusion
This project demonstrates the practical workflow of building and evaluating a quantum machine learning model under realistic constraints. While current quantum models are not yet competitive with classical approaches for fraud detection, they provide valuable insights into hybrid learning paradigms and highlight key challenges for future research.

---

## 📚 References
- IBM Quantum QML Tutorials  
- Egor Busko, *Quantum Machine Learning for Data Classification*  
- Nature Scientific Reports: *Quantum Neural Networks and QML Models*

---

## 👤 Author
**Anirudh Kumar Verma**

---

## 📜 License
This project is intended for academic and educational purposes.

