# 🎓 Assignment: Student Performance Prediction Using Artificial Neural Networks (ANN)

**Student Name:** Syed Muhammad Umer Bukhari  
**Course Name:** [Yahan apna Course Name likhein, e.g., Machine Learning / Deep Learning]  
**Instructor Name:** [Yahan apne Teacher ka naam likhein]  
**Submission Date:** December 2026  
**Repository:** [Student-Performance-Prediction-ANN](https://github.com/YOUR_USERNAME/Student-Performance-Prediction-ANN)

---

## 📌 1. Project Objective
The primary objective of this assignment is to develop and evaluate an **Artificial Neural Network (ANN)** model to predict the continuous `final_grade` of students. The project explores various network architectures, activation functions, and optimizers to find the most optimal configuration, while also comparing the ANN's performance against traditional Machine Learning baselines (Decision Tree and Random Forest).

---

## 📊 2. Dataset Overview
The dataset used for this assignment contains **71,557 records** and **25 features**, encompassing:
* **Demographics:** Age, Gender, Family Income, Parent Education.
* **Academic Behavior:** Study hours, Attendance, Previous grade, Assignments completed, Practice tests.
* **Lifestyle & Environment:** Sleep hours, Screen time, Social media hours, Internet access, Device type, School type, Extracurricular activities.
* **Target Variable:** `final_grade` (Continuous numerical value).

---

## 🛠️ 3. Methodology

### A. Data Preprocessing
1. **Missing Value Handling:** Categorical missing values (`device_type`, `extracurriculars`, `grade_category`) were imputed using the mode. Residual NaNs were dropped.
2. **Feature Mapping:** Binary categorical variables (`internet_access`, `school_type`) were label-encoded (Yes/No → 1/0, Public/Private → 1/0).
3. **One-Hot Encoding:** Applied `pd.get_dummies()` to nominal categorical variables (e.g., Gender, Family Income) to convert them into numerical format.
4. **Feature Selection:** Dropped irrelevant/target-leakage columns (`student_id`, `grade_category_*`, `pass_fail_*`) from the feature set `X`.
5. **Data Splitting:** The dataset was split into **75% Training** and **25% Testing** sets (`random_state=42`).
6. **Feature Scaling:** Applied `StandardScaler` to normalize the feature space, ensuring stable and faster convergence for the Neural Network.

### B. Model Development
A total of **9 models** were trained and evaluated:
* **7 ANN Models:** Varied by Activation Functions (ReLU, Tanh, Sigmoid), Optimizers (Adam, SGD, RMSprop, AdamW), and Epochs (20, 50, 100).
* **2 ML Baselines:** Decision Tree Regressor and Random Forest Regressor (to benchmark ANN performance).

---

## 📈 4. Results & Comparison

### 🧠 ANN Models Performance
| Model | Activation | Optimizer | Epochs | Train R² | Test R² | Test MAE | Test Loss |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Model 1** | ReLU | Adam | 20 | 0.818 | 0.805 | 4.290 | 28.879 |
| **Model 2** | Tanh | SGD | 20 | 0.822 | 0.797 | 4.377 | 30.086 |
| 🏆 **Model 3**| **Sigmoid**| **RMSprop**| **50** | **0.817** | **0.813** | **4.208** | **27.760** |
| **Model 4** | ReLU | Adam | 100 | 0.890 | 0.730 | 5.020 | 40.021 *(Overfit)*|
| **Model 5** | Sigmoid | Adam | 20 | 0.778 | 0.780 | 4.498 | 32.602 |
| **Model 6** | ReLU | RMSprop | 20 | 0.829 | 0.778 | 4.568 | 32.884 |
| **Model 7** | ReLU | AdamW | 20 | 0.823 | 0.808 | 4.261 | 28.468 |

### 🌳 Machine Learning Baselines
| Model | Train R² | Test R² | Test MAE | Status |
| :--- | :--- | :--- | :--- | :--- |
| Decision Tree | 1.000 | 0.317 | 0.000 | ❌ Severe Overfitting |
| Random Forest | 0.962 | 0.730 | 5.042 | ✅ Good Baseline |

---

## 🏆 5. Conclusion
Based on the experimental results, **Model 3** (Sigmoid activation with RMSprop optimizer for 50 epochs) emerged as the most robust and optimal configuration. 
* It achieved a **Test R² of ~0.813** and a **Test MAE of ~4.20**.
* The close proximity between Training R² (0.817) and Testing R² (0.813) indicates **excellent generalization** with no significant overfitting.
* In contrast, deeper networks (Model 4) and unconstrained Decision Trees suffered from severe overfitting, proving that a simpler, well-tuned ANN architecture is highly effective for this regression task.

---

## 💻 6. How to Run This Assignment
1. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Student-Performance-Prediction-ANN.git
