# CarePulse – Multi-Disease Early Warning System Using IoT and AI

**CarePulse** is an IoT and Artificial Intelligence-based health monitoring system designed to monitor vital health parameters and identify possible health risks at an early stage. It collects real-time sensor readings, processes health data, and uses machine learning models to classify potential health conditions.

## Project Overview

CarePulse integrates IoT sensors, a web application, and machine learning algorithms to provide continuous health monitoring and risk screening.

The system collects vital parameters such as heart rate, SpO₂, body temperature, and ECG-related signals using ESP32 and connected sensors. The collected readings are transmitted to ThingSpeak and retrieved by a Python Flask application for monitoring and analysis.

## System Architecture

```text
        IoT Sensors
             |
            ESP32
             |
         ThingSpeak
             |
       Python Flask
             |
       Data Processing
             |
       Machine Learning
             |
     Health Risk Screening
             |
       Web Dashboard
             |
    Reports and Alerts
```

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Microcontroller for collecting and transmitting sensor data |
| MAX30102 | Heart rate and SpO₂ monitoring |
| AD8232 | ECG-related signal acquisition |
| MLX90614 | Non-contact temperature measurement |
| GSR Sensor | Skin conductance monitoring |

## Artificial Intelligence and Machine Learning

CarePulse uses three machine learning algorithms to classify possible health conditions:

1. **Random Forest Classifier** – Uses multiple decision trees to make predictions. The implemented model uses 300 trees.
2. **Logistic Regression** – Performs classification using relationships between input features and target classes.
3. **XGBoost Classifier** – Uses gradient boosting to improve classification performance.

The models are trained using a dataset containing 10,000 records and nine predictor features.

### Input Features

- Age
- Gender
- Height
- Weight
- Humidity
- Temperature
- Heart Rate
- SpO₂
- Diastolic Blood Pressure

### Predicted Health Categories

The system classifies health data into the following 10 categories:

1. Bradycardia
2. Fever
3. Healthy
4. Hypertension
5. Hypotension
6. Hypoxemia
7. Obesity
8. Respiratory Distress
9. Tachycardia
10. Underweight

## Machine Learning Workflow

1. Collect the health dataset.
2. Preprocess the data and handle missing values.
3. Encode categorical features.
4. Split the dataset into training and testing sets (80:20).
5. Apply feature scaling using StandardScaler.
6. Train Random Forest, Logistic Regression, and XGBoost models.
7. Evaluate the models using classification reports and confusion matrices.
8. Save the trained models using Joblib.
9. Use the trained models for health risk screening.

## Key Features

- Real-time health monitoring.
- Multiple user profile management.
- Heart rate and SpO₂ monitoring.
- Temperature monitoring.
- AI-based health risk classification.
- Disease risk analysis.
- Health trend monitoring and forecasting.
- Health history and reports.
- CSV data export.
- Clinical report generation and printing.
- Alert notifications.
- Optional Telegram notifications.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |
| IoT Platform | ThingSpeak |
| Machine Learning | Scikit-learn, XGBoost |
| Data Processing | NumPy |
| Model Storage | Joblib |
| Hardware | ESP32 and IoT Sensors |
| Notifications | Telegram Bot API (Optional) |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_FOLDER>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure ThingSpeak

- Create a ThingSpeak account.
- Create a channel for sensor readings.
- Configure the ESP32 to send sensor data to the channel.
- Configure the Flask application with the required ThingSpeak channel details and API credentials.

### 5. Run the Application

Run the Flask application's main Python file:

```bash
python app.py
```

Replace `app.py` with the actual entry-point filename if your project uses a different name.

Open the local application URL displayed in the terminal in your browser.

## Future Enhancements

- Integration of additional medical sensors.
- Automated blood pressure monitoring.
- Improved machine learning models with larger and clinically validated datasets.
- Mobile application integration.
- Enhanced patient and doctor dashboards.
- Improved real-time notifications.
- Clinical validation and performance evaluation.

## Limitations

- The system is intended for early health-risk screening and not for medical diagnosis.
- Blood pressure and some health parameters require manual input.
- Prediction quality depends on the dataset and input data.
- Sensor readings may be affected by movement, placement, calibration, and environmental conditions.
- Internet connectivity is required for cloud-based sensor data transmission.

## Project Team

**Department:** Artificial Intelligence and Data Science  
**College:** Coorg Institute of Technology (CIT), Ponnampet  
**Academic Year:** 2026–2027

**Team Members:**
- Dhanush Gowda
- Jeevan H S
- Kaveri Ravi Padasalagi
- Shankar Hasaraddi

**Project Guide:** Mr. Harisha K J

## Disclaimer

CarePulse is an academic project developed for educational and research purposes. Its predictions are intended for preliminary health-risk screening only and should not replace professional medical advice, clinical diagnosis, or treatment.

---

**CarePulse – Smart Monitoring, Early Awareness, Better Health.**
