# DaylightGuard AI

**Daylight Glare Risk Prediction and Adaptive Shading Optimization from Building Geometry and Solar Weather Paths**

DaylightGuard AI is a modular Django & Machine Learning web platform that integrates room and fenestration geometry, solar weather observations (Open-Meteo API & manual entry), `pvlib` solar position modeling, leakage-free Decision Tree and Random Forest classifiers, adaptive 0%–100% shading optimization, model explainability, Chart.js analytics, and user-isolated PDF/CSV reporting.

---

## Modular Architecture

```
DaylightGuard_AI/
├── DaylightGuard_AI/       # Core Django settings, URLs, WSGI/ASGI
├── Admin_Portal/           # Administrator dashboard, user management, ML training, audit log
├── User_Portal/            # User workspace dashboard & landing page
├── accounts/               # Custom User model, registration, user/admin login, profile, password reset
├── buildings/              # Building, room & window geometry CRUD and SI validation
├── weather/                # Open-Meteo API integration & manual solar weather observations
├── solar_analysis/         # pvlib solar elevation, azimuth, incidence & exposure analysis
├── datasets/               # Admin CSV upload, preview, missing/duplicate analysis & validation
├── glare_prediction/       # TrainedMLModel registry & GlarePrediction inference views
├── shading_optimization/   # 0%–100% adaptive shading simulation & daylight trade-off analysis
├── explainability/         # Global feature importance, tree rules, SHAP / tree-path contributions
├── analytics/              # Separate User & Admin Chart.js interactive dashboards
├── reports/                # User-isolated PDF (ReportLab) and CSV report generation
├── notifications/          # In-app notification inbox & optional SMTP alerts
├── ml_engine/              # Preprocessing, physics feature engineering, training, evaluation, inference
├── services/               # Reusable domain services keeping business logic out of views
├── data/                   # Simulated reference dataset & schema documentation
├── templates/              # Bootstrap 5 responsive templates & portal layouts
├── static/                 # Custom CSS & Chart.js/UI JavaScript
├── notebooks/              # Exploratory notebook
├── knowledge_base/         # Daylight glare physics notes
├── docs/                   # Architecture documentation
└── tests/                  # End-to-end integration tests
```

---

## Local Development Setup (Windows / Linux / macOS)

1. **Create and activate a virtual environment**
   ```powershell
   cd d:\daylight\DaylightGuard_AI
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

2. **Install dependencies**
   ```powershell
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   Copy `.env.example` to `.env` and set a strong `SECRET_KEY`. By default, `DB_ENGINE=sqlite` is configured for local development.

4. **Apply database migrations**
   ```powershell
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create an administrator account**
   ```powershell
   python manage.py createsuperuser
   ```
   *(Superusers automatically receive the Administrator role required for `/accounts/admin-login/` and `/admin-portal/`.)*

6. **Run the development server**
   ```powershell
   python manage.py runserver 127.0.0.1:8000
   ```
   Access the application at:
   - `http://127.0.0.1:8000/`
   - `http://localhost:8000/`

7. **Quick Workflow Verification**
   - Sign in at `/accounts/admin-login/` with your superuser credentials.
   - Upload `data/daylight_glare_reference_simulated.csv` in **Datasets & EDA**.
   - Train both **Decision Tree** and **Random Forest** models in **ML Training & Metrics**.
   - Register or sign in as a standard user at `/accounts/login/`, add a building in **Buildings & Geometry**, and run **Predict Glare Risk** to view solar position, ML classification, 0%–100% adaptive shading curve, explainability, and downloadable PDF/CSV reports.

---

## Running Tests

```powershell
python manage.py check
python manage.py test --verbosity=2
```
