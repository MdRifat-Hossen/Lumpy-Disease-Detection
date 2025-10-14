# 🧠 Explainable Machine Learning Framework for Detecting Lumpy Skin Disease (LSD)

### 📘 Overview
This repository implements an **Explainable Machine Learning (XAI) framework** for detecting *Lumpy Skin Disease (LSD)* in cattle using **environmental and climate data**.  
The study presents a **comparative analysis of 11 classification algorithms**—including traditional, ensemble, and boosting-based models—to identify LSD outbreaks with **high accuracy and interpretability**.  

The **CatBoost classifier** achieved the **best performance** with:
- ✅ Accuracy: **98%**
- ✅ Precision: **91%**
- ✅ Recall: **91%**
- ✅ F1-score: **91%**

Explainability was ensured through **SHAP** and **LIME**, making the model transparent and suitable for real-world veterinary and environmental applications.

---

## 🧩 Key Features
- Comparative evaluation of **11 ML algorithms**:
  - Logistic Regression  
  - KNN  
  - Decision Tree  
  - Random Forest  
  - SVM  
  - AdaBoost  
  - Gradient Boosting  
  - XGBoost  
  - CatBoost  
  - Stacking  
  - Voting Classifiers  

- **Explainable AI Integration**:
  - SHAP (SHapley Additive Explanations) for global interpretability  
  - LIME (Local Interpretable Model-Agnostic Explanations) for local interpretability  

- **Data-driven insights** on climate and environmental factors affecting LSD spread, including:
  - Cloud cover (`cld`)
  - Diurnal temperature range (`dtr`)
  - Frost frequency (`frs`)
  - Elevation and land cover types

---

## 📊 Dataset
**Source:** Mendeley Data Archive – *Lumpy Skin Disease Dataset* by E. Afshari Safavi (2021)  
📎 [Dataset DOI: 10.17632/7pyhbzb2n9.1](https://doi.org/10.17632/7pyhbzb2n9.1)

The dataset includes:
- **24,803 records**  
- **14 key features**, including:
  - Climatic variables (temperature, precipitation, vapor pressure, etc.)
  - Geospatial factors (elevation, land cover)
  - Binary target variable (`lumpy`: 1 = infected, 0 = not infected)

---

## 🧠 Methodology
1. **Data Preprocessing**  
   - Handled missing values  
   - Encoded categorical variables  
   - Normalized numerical features  

2. **Feature Selection**  
   - Correlation analysis  
   - Tree-based importance evaluation  

3. **Model Training & Evaluation**  
   - 11 models trained and compared  
   - Evaluation metrics: Accuracy, Precision, Recall, F1-score  
   - CatBoost chosen as the optimal model  

4. **Explainability Layer**  
   - SHAP: Global feature contribution visualization  
   - LIME: Local prediction explanation  

---

## 📈 Results Summary

| Model | Accuracy | Precision | Recall | F1-score |
|--------|-----------|------------|----------|------------|
| Logistic Regression | 0.95 | 0.78 | 0.77 | 0.78 |
| KNN | 0.96 | 0.83 | 0.89 | 0.86 |
| Random Forest | 0.97 | 0.84 | 0.91 | 0.87 |
| Decision Tree | 0.97 | 0.84 | 0.92 | 0.88 |
| GBoost | 0.97 | 0.91 | 0.85 | 0.88 |
| XGBoost | 0.97 | 0.85 | 0.91 | 0.88 |
| SVM | 0.96 | 0.85 | 0.80 | 0.82 |
| AdaBoost | 0.96 | 0.84 | 0.82 | 0.83 |
| **CatBoost** | **0.98** | **0.91** | **0.91** | **0.91** |
| Stacking | 0.97 | 0.88 | 0.89 | 0.88 |
| Voting | 0.97 | 0.87 | 0.89 | 0.88 |

---

## 🧬 Explainable AI Insights
- **Top features (via SHAP importance):**
  - Cloud cover (`cld`)
  - Diurnal temperature range (`dtr`)
  - Frost days (`frs`)
  - Elevation and dominant land cover
- **Interpretability tools:**
  - `shap.summary_plot()` for global insights  
  - `lime.explanation()` for case-based decision transparency  

---

## 🧑‍💻 Authors

- ## Md. Rifat Hossen – Pabna University of Science and Technology, Bangladesh
- 📧 rifat.220614@s.pust.ac.bd

- Md. Uzzal Mia – Pabna University of Science and Technology

- Md. Noman Bhuiyan – PUST

- Manik Kumar Saha – PUST

- Rinku Islam – Varendra University, Rajshahi

- Md. Sarwar Hosain – PUST

# 📄 Published in:
IEEE 2nd International Conference on Computing, Applications and Systems (COMPAS 2025), Kushtia, Bangladesh
(Source: “Explainable Machine Learning Framework for Detecting Lumpy Skin Disease with Environmental and Climate Factors”)
```bibtex
#📚 Citation

If you use this work, please cite as:

@inproceedings{hossen2025explainable,
  title={Explainable Machine Learning Framework for Detecting Lumpy Skin Disease with Environmental and Climate Factors},
  author={Hossen, Md Rifat and Mia, Md Uzzal and Bhuiyan, Md Noman and Saha, Manik Kumar and Islam, Rinku and Hosain, Md Sarwar},
  booktitle={IEEE 2nd International Conference on Computing, Applications and Systems (COMPAS)},
  year={2025},
  organization={IEEE},
  address={Kushtia, Bangladesh}
}
