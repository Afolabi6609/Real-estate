# Django Project Setup Guide 🐍

This guide explains how to create and run a new Django project in Visual Studio Code (VS Code).

---

## 📌 Prerequisites
Make sure you have the following installed:
- [Python](https://www.python.org/downloads/) (>= 3.8)
- [pip](https://pip.pypa.io/en/stable/)
- [virtualenv](https://pypi.org/project/virtualenv/) (optional but recommended)
- [Django](https://www.djangoproject.com/)

---

## 🚀 Step 1: Create a Project Folder
```bash
mkdir myproject
cd myproject
🚀 Step 2: Create a Virtual Environment
bash
Copy
Edit
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows
venv\Scripts\activate

# On Mac/Linux
source venv/bin/activate
🚀 Step 3: Install Django
bash
Copy
Edit
pip install django
🚀 Step 4: Create a Django Project
bash
Copy
Edit
django-admin startproject mysite .
This creates the following structure:

markdown
Copy
Edit
myproject/
│── manage.py
│── mysite/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   ├── wsgi.py
🚀 Step 5: Run the Development Server
bash
Copy
Edit
python manage.py runserver
Visit: 👉 http://127.0.0.1:8000/

🚀 Step 6: Create an App
bash
Copy
Edit
python manage.py startapp myapp
📂 Project Structure after Creating an App
kotlin
Copy
Edit
myproject/
│── manage.py
│── mysite/
│   ├── settings.py
│   ├── urls.py
│── myapp/
│   ├── models.py
│   ├── views.py
│   ├── urls.py (create this manually)
│   ├── admin.py
│   ├── apps.py
│   ├── tests.py
🚀 Step 7: Run Migrations
bash
Copy
Edit
python manage.py makemigrations
python manage.py migrate
🚀 Step 8: Create Superuser (Admin Account)
bash
Copy
Edit
python manage.py createsuperuser
Then log in at 👉 http://127.0.0.1:8000/admin/

✅ Done!
You now have a working Django project 🎉

yaml
Copy
Edit

---

Would you like me to also **include commands for creating a Todo App with Django** (since you’re bui