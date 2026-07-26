# 🚀 CRUD-API

![Language](https://img.shields.io/badge/language-Python-blue.svg)
![Backend](https://img.shields.io/badge/backend-Django-darkgreen.svg)
![Framework](https://img.shields.io/badge/framework-Django%20REST-brightgreen.svg)
![Database](https://img.shields.io/badge/database-Recommended%3A%20PostgreSQL%2FMySQL-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

**CRUD-API** is a powerful, RESTful backend service built with Django and Django REST Framework. It provides a clean, modular architecture for handling the core operations of data management: **Create, Read, Update, and Delete**. Perfect for building scalable web applications and mobile app backends.

---

## 📸 Preview

> **Note:** Add a screenshot of your API in action here. You can use tools like Postman, Insomnia, or Thunder Client to capture API responses.

Example screenshot location: `![API Screenshot](./screenshots/api-preview.png)`

---

## 🛠️ Tech Stack

This project is built using the following core technologies:

- **Python 3.x:** The primary programming language for backend logic.
- **Django:** A high-level Python web framework for rapid development.
- **Django REST Framework:** A powerful and flexible toolkit for building REST APIs.
- **PostgreSQL/MySQL:** Relational database management systems for data persistence.
- **Docker:** Containerization for consistent deployment across environments.

---

## ✨ Key Features

- **📡 RESTful Architecture:** Follows industry-standard HTTP methods and REST conventions.
- **⚡ Full CRUD Support:** Complete functionality for Create, Read, Update, and Delete operations.
- **🔐 Authentication & Permissions:** Built-in support for user authentication and granular permissions.
- **📝 JSON-First Communication:** All data is exchanged via structured JSON for universal compatibility.
- **🛡️ Data Validation:** Comprehensive input validation ensures data integrity.
- **📚 Auto-Generated API Documentation:** Built-in Swagger/OpenAPI documentation.
- **🔌 Framework Ready:** Seamlessly integrates with React, Vue, Mobile Apps, or any HTTP client.
- **⚙️ Highly Configurable:** Easy customization to match your specific needs.

---

## 🛣️ API Endpoints

| Action | Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Create** | `POST` | `/api/items/` | Add a new record to the database. |
| **List All** | `GET` | `/api/items/` | Retrieve all records from the database. |
| **Retrieve One** | `GET` | `/api/items/{id}/` | Fetch a specific record by its unique ID. |
| **Update** | `PUT` | `/api/items/{id}/` | Update all fields of an existing record. |
| **Partial Update** | `PATCH` | `/api/items/{id}/` | Update specific fields of a record. |
| **Delete** | `DELETE` | `/api/items/{id}/` | Permanently remove a record from the database. |

---

## 🏁 Getting Started

### Prerequisites

- **Python 3.8+** installed on your system
- **pip** (Python package manager)
- **Virtual Environment** (recommended)
- **Database:** PostgreSQL or MySQL server (local or cloud-hosted)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Grantlinkz/CRUD-API.git
   cd CRUD-API
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Create a `.env` file in the project root with the following variables:
   ```env
   DEBUG=True
   SECRET_KEY=your-secret-key-here
   DB_ENGINE=django.db.backends.postgresql  # or mysql
   DB_NAME=crud_api_db
   DB_USER=your_db_user
   DB_PASSWORD=your_db_password
   DB_HOST=localhost
   DB_PORT=5432
   ```

5. **Run migrations:**
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser (optional):**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the development server:**
   ```bash
   python manage.py runserver
   ```

   The API will be available at `http://localhost:8000/api/`

---

## 🐳 Docker Setup (Optional)

To run the application using Docker:

1. **Build the Docker image:**
   ```bash
   docker build -t crud-api .
   ```

2. **Run the container:**
   ```bash
   docker run -p 8000:8000 crud-api
   ```

---

## 📖 Usage Examples

### Create a new item (POST)
```bash
curl -X POST http://localhost:8000/api/items/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sample Item",
    "description": "This is a test item"
  }'
```

### Retrieve all items (GET)
```bash
curl http://localhost:8000/api/items/
```

### Retrieve a specific item (GET)
```bash
curl http://localhost:8000/api/items/1/
```

### Update an item (PUT)
```bash
curl -X PUT http://localhost:8000/api/items/1/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Item",
    "description": "Updated description"
  }'
```

### Delete an item (DELETE)
```bash
curl -X DELETE http://localhost:8000/api/items/1/
```

---

## 📁 Project Structure

```
CRUD-API/
├── mysite/                 # Main Django project directory
├── manage.py               # Django management script
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker configuration
├── .env.example            # Example environment variables
├── README.md               # This file
└── .gitignore              # Git ignore rules
```

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch:**
   ```bash
   git checkout -b feature/YourAmazingFeature
   ```
3. **Make your changes and commit them:**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch:**
   ```bash
   git push origin feature/YourAmazingFeature
   ```
5. **Open a Pull Request**

---

## 📝 License

This project is open source and available under the MIT License. See the LICENSE file for more details.

---

## 👨‍💻 Author

**Grant Emeke Oseji**
- GitHub: [@Grantlinkz](https://github.com/Grantlinkz)
- Repository: [CRUD-API](https://github.com/Grantlinkz/CRUD-API)

---

## 🆘 Support

If you encounter any issues or have questions, please open an [issue](https://github.com/Grantlinkz/CRUD-API/issues) on GitHub.

---

**Happy Coding! 🎉**
