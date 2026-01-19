
# Expense Tracker Backend (Django REST + JWT)

## Features
- JWT Authentication
- Expense CRUD APIs
- Category management
- User-wise data isolation
- SQLite (easily switchable to MySQL)
- Clean REST architecture

## Setup
```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Auth
- POST /api/token/
- POST /api/token/refresh/

## APIs
- /api/expenses/
- /api/categories/
"# Expense-tracker" 
