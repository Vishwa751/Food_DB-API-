# 🍔 Food_DB API

A professional REST API built using Django and Django REST Framework for managing food items and restaurant-related data.

The API supports full CRUD operations and provides a scalable backend structure for food delivery, restaurant management, or menu-based applications.

---

# 🚀 Features

- ✅ Create Food Items
- ✅ Read Food Data
- ✅ Update Food Details
- ✅ Delete Food Items
- ✅ RESTful API Architecture
- ✅ JSON Request & Response
- ✅ SQLite Database Integration
- ✅ Django Admin Panel
- ✅ Scalable Backend Structure

---

# 🛠 Technologies Used

- Python
- Django
- Django REST Framework
- SQLite3
- Postman

---

# 📂 Project Structure

```bash
Food_DB_API/
│
├── Food/
│   ├── migrations/
│   ├── templates/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│
├── Food_DB_API/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│
├── manage.py
├── db.sqlite3
```

---

# ⚙️ Installation Guide

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/food-db-api.git
```

---

## 2️⃣ Navigate to Project Directory

```bash
cd food-db-api
```

---

## 3️⃣ Create Virtual Environment

```bash
python -m venv env
```

---

## 4️⃣ Activate Virtual Environment

### Windows

```bash
env\Scripts\activate
```

### Mac/Linux

```bash
source env/bin/activate
```

---

## 5️⃣ Install Required Packages

```bash
pip install django
pip install djangorestframework
```

---

# ▶️ Run the Project

## Apply Migrations

```bash
python manage.py migrate
```

---

## Start Development Server

```bash
python manage.py runserver
```

---

# 🌐 API Endpoints

## 📖 Get All Food Items

```http
GET /getfood/
```

---

## ➕ Create Food Item

```http
POST /createfood/
```

### Example Request

```json
{
    "name": "Burger",
    "price": 120,
    "quantity": 5
}
```

---

## ✏️ Update Food Item

```http
PUT /updatefood/1/
```

### Example Request

```json
{
    "name": "Cheese Burger",
    "price": 150,
    "quantity": 10
}
```

---

## ❌ Delete Food Item

```http
DELETE /deletefood/1/
```

---

# 📦 Example JSON Response

```json
[
    {
        "id": 1,
        "name": "Burger",
        "price": 120,
        "quantity": 5
    },
    {
        "id": 2,
        "name": "Pizza",
        "price": 250,
        "quantity": 3
    }
]
```

---

# 📊 CRUD Operations

| Method | Endpoint | Description |
|---|---|---|
| GET | `/getfood/` | Retrieve all food items |
| POST | `/createfood/` | Add new food item |
| PUT | `/updatefood/<id>/` | Update existing food item |
| DELETE | `/deletefood/<id>/` | Delete food item |

---

# 🔐 Admin Panel

Access Django Admin Panel:

```bash
http://127.0.0.1:8000/admin/
```

Create superuser:

```bash
python manage.py createsuperuser
```

---

# 📌 Future Enhancements

- User Authentication
- JWT Token Authentication
- Food Categories
- Search & Filtering
- Cloud Database Integration
- Deployment on Render/Heroku

---

# 👨‍💻 Author

## Vishwanath Hooli

- BCA Student
- Django REST Framework Learner
- Full Stack Developer

---

# ⭐ GitHub

If you found this project useful, please give it a ⭐ on GitHub.
