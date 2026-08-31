# RetinaScan AI - Diabetic Retinopathy Detection

An AI-powered web application for detecting and classifying Diabetic Retinopathy (DR) from retinal fundus images. Built with Django and PyTorch, featuring a ResNet50 deep learning model with Grad-CAM visual explanations.

## Features

- **AI-Powered Detection**: Upload retinal fundus images and get instant DR severity classification
- **5-Level Classification**: No DR, Mild, Moderate, Severe, and Proliferative DR
- **Grad-CAM Heatmaps**: Visual explanations showing which regions the AI focused on
- **Patient Management**: Add, edit, and track patients and their scan history
- **Dashboard**: Statistics, severity distribution charts, and recent activity
- **Doctor Profiles**: Registration and profile management for medical professionals
- **Clinical Recommendations**: AI-generated follow-up suggestions based on severity

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend | Django 5.x |
| ML Framework | PyTorch + torchvision |
| Model | ResNet50 (transfer learning) |
| Image Processing | OpenCV, Pillow, numpy |
| Database | SQLite (development) |
| Frontend | HTML, Bootstrap 5, Chart.js |

## Project Structure

```
diabetic_retinopathy/
├── dr_project/              # Django project configuration
│   ├── settings.py          # All settings (DB, apps, paths)
│   ├── urls.py              # Main URL router
│   └── wsgi.py              # Production server entry
├── detection/               # Main application
│   ├── models.py            # Database models (Patient, DetectionResult, DoctorProfile)
│   ├── views.py             # Page controllers and business logic
│   ├── urls.py              # App URL patterns
│   ├── forms.py             # HTML form definitions
│   ├── admin.py             # Django admin configuration
│   ├── ml_model/
│   │   └── predictor.py     # ResNet50 + Grad-CAM inference engine
│   └── migrations/          # Database migrations
├── templates/detection/     # HTML templates
├── media/                   # User-uploaded images
├── requirements.txt         # Python dependencies
├── manage.py                # Django CLI entry point
└── db.sqlite3               # SQLite database
```

## Quick Start

### Prerequisites

- Python 3.10+ (3.14 recommended)
- pip package manager
- 4GB+ RAM (8GB recommended for model inference)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd diabetic_retinopathy
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   venv\Scripts\activate     # Windows
   source venv/bin/activate  # macOS/Linux
   ```

3. **Install dependencies**
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Run database migrations**
   ```bash
   python manage.py makemigrations detection
   python manage.py migrate
   ```

5. **Create admin user (optional)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Start the development server**
   ```bash
   python manage.py runserver
   ```

7. **Open in browser**
   Navigate to http://127.0.0.1:8000

## Usage

1. **Register** a new doctor account at `/register/`
2. **Login** with your credentials
3. **Add patients** via the Patients menu
4. **Upload retinal images** at `/analyze/` to get AI predictions
5. **View results** with Grad-CAM heatmaps and clinical recommendations
6. **Track history** of all analyses across patients

## DR Severity Levels

| Class | Label | Description |
|-------|-------|-------------|
| 0 | No DR | No signs of diabetic retinopathy |
| 1 | Mild DR | Microaneurysms only |
| 2 | Moderate DR | More than mild but less than severe |
| 3 | Severe DR | Significant hemorrhages, exudates, or beading |
| 4 | Proliferative DR | Neovascularization, vitreous hemorrhage |

## Model Details

- **Architecture**: ResNet50 with modified final layer (5 classes)
- **Input**: 224x224 RGB retinal fundus images
- **Preprocessing**: ImageNet normalization (mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])
- **Explainability**: Grad-CAM on final convolutional layer (layer4)
- **Inference**: CPU/GPU auto-detection

> **Note**: Place your trained model weights at `detection/ml_model/dr_model.pth`. Without this file, the app runs in demo mode with untrained weights.

## Requirements

```
Django
torch
torchvision
Pillow
opencv-python
numpy
whitenoise
```

## Important Notes

- This tool is for **educational and screening purposes only**
- AI predictions should **always be verified by a qualified ophthalmologist**
- Not approved for clinical diagnosis without regulatory clearance
- Ensure patient data is handled in compliance with medical data protection regulations

## License

This project is for educational purposes. Consult the LICENSE file for details.
