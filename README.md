# MQI-Predictor
# MQI Predictor

MQI Predictor is a machine learning project designed to predict the **Manufacturing Quality Index (MQI)** based on various production and process parameters. The goal of this project is to analyze manufacturing data and build a predictive model that can estimate product quality using historical data.

By applying regression techniques and proper data preprocessing, the model learns relationships between input features and the resulting quality index, helping improve quality monitoring and decision-making in manufacturing environments.

---

## Features

* Predicts **Manufacturing Quality Index (MQI)** using machine learning
* Data preprocessing and feature engineering
* Train-test dataset splitting
* Model training using regression algorithms
* Model evaluation using **R² score**
* Reproducible results using controlled random states
* Clean and modular Python code

---

## Technologies Used

* Python
* Scikit-learn
* Pandas
* NumPy
* Matplotlib

---

## Project Structure

```
MQI-Predictor
│
├── data/
│   └── dataset.csv
│
├── notebooks/
│   └── mqi_analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── model_training.py
│   └── prediction.py
│
├── requirements.txt
└── README.md
```

## Workflow

1. Load Dataset
   Import the manufacturing dataset for analysis.

2. Data Preprocessing

   * Handle missing values
   * Feature selection
   * Data scaling if necessary

3. Train-Test Split
   Split the dataset into training and testing sets.

4. Model Training
   Train regression models to learn relationships between features and MQI.

5. Model Evaluation
   Evaluate the model performance using metrics such as:

   * R² Score
   * Mean Squared Error (optional)

6. Prediction
   Use the trained model to predict MQI for new data.

---

## 📊 Output

The model predicts the **Manufacturing Quality Index (MQI)** based on input parameters and evaluates performance using the R² score.

```
Model Performance
R² Score: 0.18
```

---

## Future Improvements

* Hyperparameter tuning
* Support for multiple regression algorithms
* Model comparison and benchmarking
* Deployment as a web application
* Integration with real-time manufacturing data

---

## Contributing

Contributions are welcome. If you'd like to improve this project:

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a pull request

---

## 📜 License

This project is open-source.

---

⭐ If you found this project useful, consider giving it a star!

