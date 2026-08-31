# AGENTS.md - AI Agent Instructions

## Project Overview

This is a Django-based web application for AI-powered Diabetic Retinopathy (DR) detection from retinal fundus images. The ML model uses ResNet50 with Grad-CAM for explainable predictions.

## Code Style & Conventions

- Follow PEP 8 for Python code
- Use Django's built-in features and conventions
- Models: singular, PascalCase (e.g., `DetectionResult`)
- Views: snake_case with descriptive names (e.g., `patient_detail`)
- Templates: located in `templates/detection/`
- Use Django's ORM for database queries (not raw SQL)

## Architecture

- **MVC Pattern**: Django follows Model-View-Template (MVT)
  - Models: `detection/models.py`
  - Views: `detection/views.py`
  - Templates: `templates/detection/`
- **URL Routing**: `dr_project/urls.py` → `detection/urls.py`
- **ML Inference**: Singleton pattern in `detection/ml_model/predictor.py`

## Key Files

| File | Purpose |
|------|---------|
| `dr_project/settings.py` | All Django configuration |
| `detection/models.py` | Database schema |
| `detection/views.py` | Business logic |
| `detection/forms.py` | Form validation |
| `detection/urls.py` | URL patterns |
| `detection/ml_model/predictor.py` | ML model code |

## Security Notes

- Never commit `SECRET_KEY` to version control
- Never commit `.env` files with real credentials
- Use environment variables for sensitive settings
- The current `SECRET_KEY` in settings.py is for development only
- Always validate file uploads (images only)
- Use `@login_required` decorator for protected views

## Database

- Default: SQLite (file-based, no server needed)
- Migrations: `python manage.py makemigrations` then `migrate`
- Models use `BigAutoField` for primary keys

## ML Model

- Model weights path: `detection/ml_model/dr_model.pth`
- Without weights file, runs in demo mode (random predictions)
- Input: 224x224 RGB images
- Output: 5-class softmax probabilities
- Grad-CAM generates heatmap overlays

## Testing

- Run Django tests: `python manage.py test`
- Test coverage: `coverage run manage.py test`

## Common Commands

```bash
# Setup
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

# Database
python manage.py makemigrations detection
python manage.py migrate
python manage.py createsuperuser

# Run
python manage.py runserver
python manage.py runserver 0.0.0.0:8000  # Network access
```

## Do NOT

- Edit `manage.py` (Django auto-generated)
- Store secrets in code
- Commit the `venv/` folder
- Commit `db.sqlite3` or media uploads
- Commit trained model files (*.pth)
- Disable CSRF protection
- Skip `@login_required` on protected views
