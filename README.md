
# 🏥 AI-Powered Healthcare Diagnosis System

## 📌 Overview

This project presents a powerful AI-driven medical diagnostic system that integrates **synthetic data generation**, **machine learning models**, and a **multi-agent AI reasoning engine**. The goal is to demonstrate how intelligent healthcare solutions can be developed using cost-effective, open-source tools and models.

---

## 🌟 Key Features

- **Synthetic Medical Data Generator**: Simulates realistic patient data for robust ML training.
- **ML-Based Disease Prediction**: Uses a RandomForest classifier trained on synthetic data.
- **Multi-Agent AI Reasoning**: Incorporates Groq's large language model to deliver deep medical insights.
- **Encrypted Patient Data Management**: Ensures secure storage and retrieval using MySQL and Fernet encryption.
- **Interactive Frontend**: Built using Streamlit to allow patient registration, diagnosis, and report generation.

---

## 🧠 System Architecture

The system is designed around modular components that communicate efficiently to provide accurate predictions and explainable analysis. Refer to the `system-architecture.svg` file in the repository for a visual representation.

---

## ⚙️ Installation & Setup

### ✅ Prerequisites

- Python 3.8+
- MySQL Server (local/cloud)
- API Key for Groq (LLM access)
- `cryptography` module to generate Fernet encryption key

### 🔧 Step-by-Step Setup

1. **Download the Source Code**

Instead of cloning the repository via Git, you can download the source code as a ZIP archive directly from the project's GitHub page.

- Navigate to the project's GitHub page.
- Click on the "Code" button and then select "Download ZIP".
- Extract the downloaded ZIP file to your desired location.

2. **Create Virtual Environment & Activate**

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install Dependencies**

```bash
pip install -r requirements.txt
```

4. **Configure Environment Variables**

Create a `.env` file in the root directory with the following contents:

```
MYSQL_HOST=localhost
MYSQL_USER=your_mysql_username
MYSQL_PASSWORD=your_mysql_password
MYSQL_PORT=3306
MYSQL_DATABASE=healthcare_db
GROQ_API_KEY=your_groq_api_key
ENCRYPTION_KEY=your_generated_fernet_key
```

> You can generate a Fernet key using:
```python
from cryptography.fernet import Fernet
print(Fernet.generate_key().decode())
```

5. **Train the ML Model**

```bash
python disease_prediction_model_training.py
```

6. **Launch the Application**

```bash
streamlit run streamlit_ui.py
```

---

## 🗂 Project Structure

| File | Purpose |
|------|---------|
| `disease_prediction_model_training.py` | Generates synthetic data and trains the disease prediction model |
| `healthcare_system.py` | Coordinates diagnosis flow, data handling, and prediction |
| `multi_agent.py` | Executes the agentic AI system using Groq's LLM |
| `patient_db_operations.py` | Secure database interaction using encrypted patient records |
| `streamlit_ui.py` | Web interface for patient registration and diagnostics |

---

## 🤖 Agentic AI Workflow

The **multi-agent AI module** (`multi_agent.py`) breaks down medical input data and applies distinct chains of logic to derive conclusions:

1. **Input Chunking**: Divides complex symptom data into smaller interpretable blocks.
2. **Agentic Chains**:
   - Symptom Analysis
   - Risk Factor Evaluation
   - Treatment Recommendations
3. **LLM Reasoning**: Uses Groq's `Mixtral 8x7B` model to reason over input in a scalable, parallelized manner.
4. **Insight Synthesis**: Generates structured medical insights and recommendations.

---

## 🧪 Tech Stack

- **Language**: Python 3.8+
- **ML Framework**: scikit-learn
- **AI Inference**: Groq LLMs
- **Database**: MySQL
- **UI**: Streamlit
- **Encryption**: Fernet (from `cryptography`)

---

## 🚀 Deployment

### Local Deployment

- Start MySQL locally or connect to a cloud-based instance.
- Run the app via Streamlit.
- Ensure `.env` variables match your MySQL and Groq API credentials.

### Cloud Deployment Suggestions

- **MySQL Services**:
  - AWS RDS (Free Tier)
  - Google Cloud SQL
  - Clever Cloud

- **App Hosting**:
  - Streamlit Cloud
  - PythonAnywhere
  - Render / Heroku (for backend services)

---

## 🙌 Contributing

1. Fork this repository (or download the source code as described above)
2. Create a new branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m "Add feature"`
4. Push your changes (if using Git): `git push origin feature-name`
5. Submit a pull request

---

## ⚠️ Disclaimer

This tool is a **research prototype** and should **not be used for real-world medical diagnosis**. Always consult a certified medical professional for healthcare decisions.

---
