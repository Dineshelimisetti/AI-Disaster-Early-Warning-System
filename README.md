# 🌩️ AI Disaster Management & Early Warning System

An AI-powered disaster prediction and early warning system that analyzes weather data using Machine Learning models to identify potential natural disaster risks, including floods, cyclones, and landslides. The system generates risk levels and provides early warnings through an API-based prediction system and email alerts to support faster emergency response.

## 🚀 Project Overview

Natural disasters can cause significant damage to human lives, infrastructure, and the environment. Early identification of potential disaster conditions can help reduce risks and improve emergency preparedness.

This project uses Machine Learning algorithms to analyze weather parameters and classify disaster risk into three levels:

- 🟢 **LOW** – Normal weather conditions with low disaster risk.
- 🟡 **MEDIUM** – Potentially dangerous weather conditions requiring attention.
- 🔴 **HIGH** – Severe weather conditions indicating a high potential disaster risk.

The system processes weather information, predicts risk levels, and generates alerts when potentially dangerous conditions are detected.

## ✨ Key Features

- **Weather Data Integration:** Collects weather information using OpenWeatherMap and WeatherAPI.
- **Machine Learning Predictions:** Uses multiple ML algorithms for disaster risk classification.
- **Risk Classification:** Categorizes predictions into LOW, MEDIUM, and HIGH risk levels.
- **FastAPI Integration:** Provides REST API endpoints for weather-based disaster risk predictions.
- **Email Alerts:** Sends notifications when high-risk conditions are identified.
- **Data Processing:** Processes and analyzes large weather datasets for model training and evaluation.
- **MongoDB Atlas:** Stores relevant application and prediction data.
- **Model Evaluation:** Compares multiple machine learning algorithms to identify suitable prediction models.

## 🧠 Machine Learning Algorithms

The project implements and evaluates the following algorithms:

| Algorithm | Purpose |
|---|---|
| Decision Tree | Rule-based disaster risk classification |
| Random Forest | Ensemble-based prediction |
| XGBoost | Gradient boosting classification |
| Logistic Regression | Classification baseline |

The models are evaluated using classification performance metrics to compare their prediction capabilities.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn, XGBoost |
| Data Processing | Pandas, NumPy |
| API Development | FastAPI |
| Database | MongoDB Atlas |
| Weather APIs | OpenWeatherMap, WeatherAPI |
| Notifications | Email Alerts |
| Model Evaluation | Accuracy, Precision, Recall, F1-score |

## 🏗️ System Architecture

```text
       Weather Data Sources
       ┌─────────────────────┐
       │  OpenWeatherMap API │
       │     WeatherAPI      │
       └──────────┬──────────┘
                  |
                  v
       Weather Data Processing
                  |
                  v
          Feature Extraction
                  |
                  v
       Machine Learning Models
       ┌─────────────────────┐
       │   Decision Tree     │
       │   Random Forest     │
       │   XGBoost           │
       │   Logistic Reg.     │
       └──────────┬──────────┘
                  |
                  v
          Risk Classification
          ┌─────────────────┐
          │   LOW           │
          │   MEDIUM        │
          │   HIGH          │
          └────────┬────────┘
                   |
                   v
             FastAPI Backend
                   |
             ┌─────┴─────┐
             v           v
        MongoDB Atlas  Email Alerts
             |
             v
       Prediction Storage
```

## 🌦️ Weather Parameters

The system analyzes weather-related parameters such as:

- Temperature
- Humidity
- Rainfall
- Wind Speed
- Atmospheric Pressure

These parameters are used as input features for Machine Learning-based risk classification.

## 📊 Dataset

- Processed more than **20,000 weather records** for model development and evaluation.
- Performed data preprocessing and feature engineering.
- Prepared weather features for Machine Learning model training and testing.
- Evaluated multiple classification algorithms.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Dineshelimisetti/AI-Disaster-Early-Warning-System.git

cd AI-Disaster-Early-Warning-System
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
```

Activate the environment:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project directory and configure the required API credentials and database connection.

```env
OPENWEATHER_API_KEY=your_openweather_api_key
WEATHER_API_KEY=your_weatherapi_key
MONGODB_URI=your_mongodb_connection_string
EMAIL_USER=your_email
EMAIL_PASSWORD=your_email_app_password
```

Never upload your actual API keys, database credentials, or email passwords to GitHub.

### 5. Run the FastAPI Application

```bash
uvicorn main:app --reload
```

Open the interactive API documentation in your browser:

```text
http://127.0.0.1:8000/docs
```

*Note: Update the startup command according to the actual location of your FastAPI application file.*

## 🔮 Prediction Workflow

1. Collect weather data from external weather APIs.
2. Process and prepare weather parameters.
3. Extract relevant features for prediction.
4. Pass the processed inputs to the trained Machine Learning model.
5. Classify disaster risk as LOW, MEDIUM, or HIGH.
6. Return prediction results through FastAPI.
7. Generate email notifications for high-risk conditions.
8. Store relevant prediction information in MongoDB Atlas.

## 📈 Model Evaluation

The implemented models are compared using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The Decision Tree model achieved approximately **99.99% accuracy** in the evaluated dataset.

*Note: This is a dataset-specific evaluation result and does not guarantee the same accuracy on unseen real-world disaster events.*

## 🎯 Key Learnings

- Developed an end-to-end Machine Learning prediction workflow.
- Integrated external weather APIs for weather data collection.
- Performed data cleaning and feature engineering on 20,000+ records.
- Implemented and compared multiple Machine Learning algorithms.
- Built REST APIs using FastAPI.
- Integrated MongoDB Atlas for data storage.
- Implemented automated email alert functionality.
- Evaluated classification models using performance metrics.

## 🔮 Future Enhancements

- Interactive real-time monitoring dashboard.
- Integration of additional meteorological data sources.
- Geographical disaster risk visualization.
- Improved model generalization using larger and more diverse datasets.
- Deployment on cloud infrastructure.
- Integration with government disaster management alert systems.

## 👨‍💻 Author

**Dinesh Elimisetti**

- GitHub: [Dineshelimisetti](https://github.com/Dineshelimisetti)
- Project: [AI Disaster Early Warning System](https://github.com/Dineshelimisetti/AI-Disaster-Early-Warning-System)

---

⭐ If you find this project interesting, consider giving the repository a star!
