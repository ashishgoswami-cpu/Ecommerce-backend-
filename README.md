# Ecommerce-backend-
A RESTful backend application built using Spring Boot that manages product and category data for an e-commerce system. The application provides CRUD APIs for managing categories and products and connects to a MySQL database.

🚀Tech Stack
- Java 17+
- Spring Boot
- Spring Data JPA (Hibernate)
- MySQL
- Maven
- REST API

📌 Features
- Create, Read, Update, Delete Categories
- Create, Read, Update, Delete Products
- One-to-Many relationship between Category and Product
- Database integration using JPA/Hibernate
- Environment variable-based configuration (for deployment)

PROJECT STRUCTURE : 
src/main/java/
 ├── controller
 ├── service
 ├── repository
 ├── model (entities)
 └── ProductcatalogApplication.java

🔗 API Endpoints
- Category APIs
  GET - /api/categories

- Product APIs
  GET /api/products
  GET /api/products/categories/{categoryId}

