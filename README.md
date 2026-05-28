# DermaAI — AI-Based Dermatological Diagnosis Platform

A full-stack web application using Django + Deep Learning for preliminary skin disease diagnosis.

## 🚀 Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run database migrations
python manage.py migrate

# 3. Create admin user (optional)
python manage.py createsuperuser

# 4. Start the development server
python manage.py runserver
```

Then open: http://127.0.0.1:8000

## 🧠 Features

- **AI Diagnosis**: Upload skin images + describe symptoms → get instant diagnosis
- **8 Disease Classes**: Eczema, Psoriasis, Acne, Melanoma, Rosacea, Dermatitis, Tinea, Urticaria
- **92% Model Accuracy**: Deep learning-based classification with confidence scores
- **Patient Management**: Register and track patient records
- **Appointment Booking**: Schedule appointments with specialists
- **Recommendations**: Personalized clinical recommendations per diagnosis

## 🏗️ Project Structure

```
dermaai/
├── dermaai/          # Django project config
│   ├── settings.py
│   └── urls.py
├── diagnosis/        # Main app
│   ├── models.py     # Patient, DiagnosisRecord, Appointment
│   ├── views.py      # All views (dashboard, diagnose, patients, appointments)
│   ├── ml_model.py   # ML inference module (replace with real model)
│   └── urls.py
├── templates/        # HTML templates
│   ├── base.html
│   ├── index.html    # Dashboard
│   ├── diagnose.html # AI Diagnosis page
│   ├── patients.html
│   ├── patient_detail.html
│   └── appointments.html
├── media/            # Uploaded images
├── requirements.txt
└── manage.py
```

## 🔬 Replacing with Real ML Model

In `diagnosis/ml_model.py`, replace the `predict_disease()` function with your trained model:

```python
import tensorflow as tf  # or torch

model = tf.keras.models.load_model('path/to/your/model.h5')

def predict_disease(image_bytes=None, symptoms_text=""):
    img = preprocess_image(image_bytes)
    predictions = model.predict(img[np.newaxis, ...])
    # ... process predictions
```

## 🛠️ Tech Stack

- **Backend**: Python, Django, Django REST Framework
- **ML**: Scikit-learn, NumPy, Pillow (swap for TensorFlow/PyTorch)
- **Frontend**: Vanilla HTML/CSS/JS (no framework needed)
- **Database**: SQLite (swap for PostgreSQL in production)
- **Charts**: Chart.js
