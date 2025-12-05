# 🏏 First Innings Score Prediction – IPL  
A Machine Learning Project for Predicting IPL First Innings Scores

This project focuses on building a machine learning model capable of predicting the **first-innings score** in Indian Premier League (IPL) cricket matches. By analyzing historical match data and engineering meaningful features, the model aims to estimate a reasonable score range before the innings is completed.


![First Innings Score Prediction – IPL ](./assets/image.png)


---

## 📊 Project Overview

Predicting first-innings scores in T20 cricket is extremely challenging due to the fast-paced and unpredictable nature of the game.  
This project solves that challenge using:

- Exploratory data analysis  
- Cleaning and transforming match-level information  
- Handling categorical features  
- Multiple machine learning models  
- Model comparison and selection  

The final selected model is **Linear Regression**, as it produced the lowest error and the most consistent results.

---

## 📁 Dataset Information

The dataset contains ball-by-ball and match-level statistics from multiple IPL seasons.  
Data includes:

- Teams  
- Venue  
- Toss and decision  
- Runs scored  
- Overs and balls  
- Wickets fallen  
- Run rates  
- Match dates  

---

## 🔍 Data Exploration

Exploration steps included:

- Inspecting dataset size, structure, and missing values  
- Understanding distributions of key variables  
- Analyzing scoring patterns over seasons  
- Converting date column to datetime format  
- Filtering out unwanted or incomplete match records  

---

## 🧹 Data Cleaning & Preprocessing

Data preprocessing involved:

- Handling categorical variables (teams, venue, toss winner, etc.)  
- Label encoding or one-hot encoding where applicable  
- Converting date-based information into training and test splits  
- Removing redundancy and standardizing formats  
- Engineering features crucial to scoring prediction  

---

## ⚙️ Model Building

Five machine learning algorithms were experimented with:

1. **Linear Regression**  
2. **Decision Tree Regressor**  
3. **Random Forest Regressor**  
4. **Adaptive Boosting (AdaBoost)**  
5. **AdaBoost with Linear Regression**

After evaluating model performance:

📌 **Linear Regression performed best** and was selected as the final model.

Attempts to boost the LR model with AdaBoost did not significantly improve performance, so the simple LR model was retained for prediction.

---

## 🎯 Predictions

The trained model (trained on IPL Seasons 1–10) produced predictions for Seasons 11–12 (2018–2019).  

---

## 🛠️ Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib / Seaborn  
- Scikit-Learn  

---

## 🚀 How to Run the Project

1. Clone the repository:
```

git clone <your-repo-url>

```

2. Install dependencies:
```

pip install -r requirements.txt

```

3. Launch the notebook:
```

jupyter notebook "First Innings Score Prediction - IPL.ipynb"

```

4. Run the cells to preprocess data, train the model, and generate predictions.

---

## 📌 Future Enhancements

Potential improvements include:

- Adding deep learning models  
- Using live match data for real-time score prediction  
- Improving feature engineering with weather, pitch reports, and player form  
- Deploying the model via a web interface or API  

---

## 📄 License

This project is released under the **MIT License**.

---

## ⭐ Acknowledgements

Thanks to publicly available IPL datasets and cricket analytics communities for making research in sports data science more accessible.
