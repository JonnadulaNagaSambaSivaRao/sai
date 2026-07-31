# 🚀 FastAPI Product Management API

<div align="center">

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)

### 📦 A Simple CRUD REST API using FastAPI, SQLAlchemy, and SQLite

</div>

---

# 📖 Overview

This project is a **Product Management REST API** built using **FastAPI**. It performs complete **CRUD (Create, Read, Update, Delete)** operations and stores product information in a **SQLite** database using **SQLAlchemy ORM**.

The API automatically generates interactive documentation using **Swagger UI**.

---

# ✨ Features

- ➕ Create a Product
- 📋 Get All Products
- 🔍 Get Product by ID
- ✏️ Update Product
- 🗑️ Delete Product
- 💾 SQLite Database
- ⚡ SQLAlchemy ORM
- 📄 Automatic Swagger Documentation

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| 🐍 Python | Programming Language |
| ⚡ FastAPI | REST API Framework |
| 🗄️ SQLite | Database |
| 🔗 SQLAlchemy | ORM |
| ✅ Pydantic | Data Validation |
| 🚀 Uvicorn | ASGI Server |

---

# 📂 Project Structure

```text
Product_API/
│
├── main.py
├── products.db
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/Product_API.git
```

```bash
cd Product_API
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv .venv
```

Activate

**Windows**

```bash
.venv\Scripts\activate
```

**Linux / Mac**

```bash
source .venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy pydantic
```

---

# ▶️ Run the Application

```bash
uvicorn main:app --reload
```

Server

```
http://127.0.0.1:8000
```

---

# 📘 API Documentation

Swagger UI

```
http://127.0.0.1:8000/docs
```

ReDoc

```
http://127.0.0.1:8000/redoc
```

---

# 📌 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/products/` | Create Product |
| GET | `/products/` | Get All Products |
| GET | `/products/{id}` | Get Product by ID |
| PUT | `/products/{id}` | Update Product |
| DELETE | `/products/{id}` | Delete Product |

---

# 📝 Request Example

### Create Product

```json
{
    "name": "Laptop",
    "price": 55000,
    "quantity": 5
}
```

---

# 📤 Response Example

```json
{
    "id": 1,
    "name": "Laptop",
    "price": 55000,
    "quantity": 5
}
```

---

# 💾 Database Schema

| Column | Type |
|---------|------|
| id | Integer |
| name | String |
| price | Float |
| quantity | Integer |

---

# 🔄 CRUD Operations

### ➕ Create

Adds a new product to the database.

---

### 📖 Read

Retrieve all products or a single product by ID.

---

### ✏️ Update

Modify the details of an existing product.

---

### 🗑️ Delete

Remove a product from the database.

---

# 📸 Swagger Preview

After running the application, open:

```
http://127.0.0.1:8000/docs
```

You'll be able to test every API directly from your browser.

---

# 📚 Learning Outcomes

This project demonstrates:

- FastAPI fundamentals
- REST API development
- CRUD operations
- SQLAlchemy ORM
- SQLite database integration
- Dependency Injection
- Pydantic validation
- Automatic API documentation

---

# 👨‍💻 Author

**Jonnadula Naga Samba Siva Rao**

---

<div align="center">

### ⭐ If you found this project helpful, consider giving it a Star! ⭐

</div>
