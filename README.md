# Student Registration System using AJAX & Django

This project is a web-based student registration system built with Django. It features a registration form that submits data asynchronously using AJAX, providing a smooth user experience without page reloads.

## Features
- **Asynchronous Registration**: Submit form data using jQuery AJAX.
- **Form Validation**: Server-side validation for required fields and unique email constraints.
- **Dynamic Feedback**: Success and error messages displayed without refreshing the page.
- **Responsive UI**: Built with Bootstrap 5.

## File Structure

```
Program_9_ML/
├── db.sqlite3                # SQLite Database
├── manage.py                 # Django management script
├── myproject/                # Project Configuration
│   ├── settings.py           # Project settings
│   └── urls.py               # Main URL routing
├── ajax_app/                 # Application Logic
│   ├── models.py             # AjaxStudent Model
│   ├── views.py              # Logic for rendering form & handling AJAX
│   ├── urls.py               # App-specific URL routing
│   └── templates/            # HTML Templates
│       └── unique_register.html
└── README.md
```

## Installation & Setup

Follow these steps to set up the project from scratch:

### 1. Clone or Create the Project Directory
```bash
mkdir Program_9_ML
cd Program_9_ML
```

### 2. Install Django
Ensure you have Python installed, then run:
```bash
pip install django
```

### 3. Initialize the Project & App
```bash
django-admin startproject myproject .
python manage.py startapp ajax_app
```

### 4. Apply Migrations
Create the database tables:
```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Run the Server
```bash
python manage.py runserver
```

### 6. Access the Application
Open your browser and navigate to:
[http://127.0.0.1:8000/reg_ajax/](http://127.0.0.1:8000/reg_ajax/)

---

## Screenshots

### 1. Registration Page (Empty/404 handling)
When visiting the root URL, Django shows the available routes:
<img width="1919" height="1022" alt="Screenshot 2026-05-12 120907" src="https://github.com/user-attachments/assets/c5ec49e5-31e0-49ba-bdb5-01dffbd78afa" />


### 2. Successful Registration
Data submitted via AJAX without a page refresh:
<img width="1912" height="968" alt="Screenshot 2026-05-12 122826" src="https://github.com/user-attachments/assets/93a78a53-022e-4f37-a488-c3f10faa3e63" />


### 3. Error Handling (Duplicate Email)
Server-side validation prevents duplicate registrations:
<img width="1917" height="972" alt="Screenshot 2026-05-12 122728" src="https://github.com/user-attachments/assets/2e366a5e-e11e-4afc-ae4b-2d20844169be" />

# 1. Install Django
pip install django

# 2. Create the project and app (if starting fresh)
django-admin startproject myproject .
python manage.py startapp ajax_app

# 3. Create database migrations
python manage.py makemigrations

# 4. Apply migrations to create the database
python manage.py migrate

# 5. Start the development server
python manage.py runserver


---


