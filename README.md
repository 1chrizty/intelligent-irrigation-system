# Intelligent Irrigation System using Machine Learning

## 📖 Overview
This project implements an Intelligent Irrigation System using Machine Learning to determine whether irrigation is required for crops based on environmental conditions. By analyzing soil moisture, temperature, and crop type, the system predicts whether the water pump should be turned ON or OFF, helping optimize water usage and improve agricultural efficiency.

## 🎯 Objective
- Automate irrigation decisions
- Reduce water wastage
- Support smart and sustainable agriculture
- Improve crop productivity through data-driven decisions

## 📊 Dataset
The dataset consists of the following features:
- **Crop** (categorical)
- **Soil Moisture** (numerical)
- **Temperature** (numerical)
- **Pump Status** (binary: 1 = ON, 0 = OFF)

- Total records: 200
- No missing values

## ⚙️ Methodology
1. **Data Loading & Exploration**
   - Checked data types, shape, and summary statistics
   - Visualized soil moisture distribution

2. **Data Preprocessing**
   - Encoded categorical crop data using Label Encoding
   - Applied log transformation to moisture and temperature

3. **Model Building**
   - Used **Linear Regression**
   - Split data into training and testing sets (80/20)

4. **Prediction Logic**
   - If predicted value ≥ 0.5 → Pump ON
   - Else → Pump OFF

5. **Model Evaluation**
   - Mean Squared Error (MSE)
   - R² Score

## 📈 Results
- **Mean Squared Error:** ~0.076
- **R² Score:** ~0.56

The results show that **soil moisture is the most influential factor** in irrigation decisions. The model effectively predicts when irrigation is required, ensuring efficient water usage.

## 🧠 Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib & Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## 🚀 Conclusion
This Intelligent Irrigation System demonstrates how machine learning can be applied to real-world agricultural problems. By activating irrigation only when necessary, the system helps conserve water, reduce costs, and promote sustainable farming practices.

## 📌 Future Improvements
- Use advanced models (Decision Trees, Random Forest, Logistic Regression)
- Integrate real-time IoT sensor data
- Deploy as a web or mobile application
- Improve prediction accuracy with larger datasets

---

## 👨‍💻 Author
**Christy C Mathai**  
Aspiring Data Analyst & Data Scientist | Python & Data Visualization Enthusiast
