# Ecommerce API with FastAPI Framework

A robust and scalable RESTful API for e-commerce applications built with FastAPI. This API provides comprehensive endpoints for product management, user authentication, shopping cart operations, and order processing with PostgreSQL database integration.

## Table of Contents

- [Ecommerce API with FastAPI Framework](#ecommerce-api-with-fastapi-framework)
  - [Table of Contents](#table-of-contents)
  - [Demo](#demo)
  - [Features](#features)
  - [Technologies Used](#technologies-used)
  - [API Endpoints](#api-endpoints)
  - [Screenshots](#screenshots)
  - [Installation](#installation)
  - [Environment Setup](#environment-setup)
  - [Database Setup](#database-setup)
  - [Usage](#usage)
  - [Error Handling](#error-handling)
  - [Contributing](#contributing)
  - [License](#license)


## Demo

> [!IMPORTANT]
> The Render.com free plan may experience a short delay (approximately 1 minute) when starting up. Please be patient for the initial access.

- **Render.com**
	- [Swagger](https://ecommerce-jgao.onrender.com/docs)
	- [ReDoc](https://ecommerce-jgao.onrender.com/redoc)

- **Online Code**
	- [Github1s](https://github1s.com/aliseyedi01/Ecommerce-Api)

- **Database**
	- [dbdiagram](https://dbdiagram.io/d/6574832756d8064ca0b3b776)


## Features

- **Product Management:**
	- Full CRUD operations for products
	- Category management
	- Product search and filtering
	- Image upload and management
	
- **User Authentication & Authorization:**
	- JWT-based authentication
	- Role-based access control (Admin/User)
	- Secure password hashing with bcrypt
	- Token refresh mechanism
	
- **Cart & Order Management:**
	- Shopping cart CRUD operations
	- Real-time cart updates
	- Order processing and history
	- Multiple payment method support
	
- **Account Management:**
	- User profile management
	- Address management
	- Order history tracking
	
- **API Documentation:**
	- Interactive Swagger UI documentation
	- Alternative ReDoc documentation
	- Detailed API endpoint descriptions


## Technologies Used

- **Core Framework:**
	- FastAPI (v0.104.1): Modern, high-performance web framework
	- Uvicorn (v0.24.0): Lightning-fast ASGI server
	- Pydantic (v2.5.1): Data validation using Python type annotations
	
- **Database:**
	- PostgreSQL: Primary database
	- SQLAlchemy (v2.0.23): SQL toolkit and ORM
	- Alembic (v1.12.1): Database migration tool
	
- **Authentication:**
	- python-jose (v3.3.0): JWT token handling
	- passlib (v1.7.4): Password hashing
	- bcrypt (v4.1.1): Password hashing algorithm
	
- **Development Tools:**
	- python-dotenv (v1.0.0): Environment variable management
	- email-validator (v2.1.0): Email validation
	- psycopg2-binary (v2.9.9): PostgreSQL adapter


## API Endpoints

| Endpoint                          | HTTP Method | Path                                      | Description                                             | User Type       |
|-----------------------------------|-------------|-------------------------------------------|---------------------------------------------------------|-----------------|
| Product List                      | GET         | `/products/`                              | Get a list of all products                               | User            |
| Create Product                    | POST        | `/products/`                              | Create a new product                                     | Admin           |
| Retrieve Product by ID            | GET         | `/products/{id}/`                         | Get details of a specific product by ID                  | User            |
| Update Product by ID              | PUT         | `/products/{id}/`                         | Update details of a specific product by ID               | Admin           |
| Delete Product by ID              | DELETE      | `/products/{id}/`                         | Delete a specific product by ID                          | Admin           |
| Category List                     | GET         | `/categories/`                            | Get a list of all categories                             | User            |
| Create Category                   | POST        | `/categories/`                            | Create a new category                                    | Admin           |
| Retrieve Category by ID           | GET         | `/categories/{id}/`                       | Get details of a specific category by ID                 | User            |
| Update Category by ID             | PUT         | `/categories/{id}/`                       | Update details of a specific category by ID              | Admin           |
| Delete Category by ID             | DELETE      | `/categories/{id}/`                       | Delete a specific category by ID                         | Admin           |
| User List (Admin Only)            | GET         | `/users/`                                 | Get a list of all users (admin-only)                     | Admin           |
| Get User By ID (Admin Only)       | GET         | `/users/{user_id}/`                       | Get details of a specific user by ID (admin-only)       | Admin           |
| Create User (Admin Only)          | POST        | `/users/`                                 | Create a new user (admin-only)                           | Admin           |
| Update User By ID (Admin Only)    | PUT         | `/users/{user_id}/`                       | Update details of a specific user by ID (admin-only)    | Admin           |
| Delete User By ID (Admin Only)    | DELETE      | `/users/{user_id}/`                       | Delete a specific user by ID (admin-only)               | Admin           |
| Get My Account Info               | GET         | `/account/`                               | Get information about the authenticated user            | User            |
| Edit My Account Info              | PUT         | `/account/`                               | Edit the information of the authenticated user           | User            |
| Remove My Account                 | DELETE      | `/account/`                               | Remove the account of the authenticated user             | User            |
| User Signup                       | POST        | `/auth/signup/`                           | Register a new user                                      | User            |
| User Login                        | POST        | `/auth/login/`                            | Authenticate and generate access tokens for a user       | User            |
| Refresh Access Token              | POST        | `/auth/refresh/`                          | Refresh an access token using a refresh token             | User            |
| Swagger UI                        | -           | `/docs/`                                  | Swagger UI for API documentation                         | User            |
| Swagger JSON (without UI)         | -           | `/openapi.json`                           | OpenAPI JSON for API documentation without UI           | User            |
| ReDoc UI                          | -           | `/redoc/`                                | ReDoc UI for API documentation                           | User            |


## Screenshots 

![Swagger UI Screenshot](./289273411-d7262b0d-161c-4324-b343-27eeb0ec302a.png)


![ReDoc UI Screenshot](./289282953-0d8bc0bf-0eac-4e96-812d-f3e09783efb0.png)

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/aliseyedi01/Ecommerce-Api.git
   ```

2. **Navigate to the project directory:**

   ```bash
   cd Ecommerce-Api
   ```

3. **Create a virtual environment:**

   ```bash
   python3 -m venv venv
   ```

4. **Activate the virtual environment:**

   On Windows:
   ```bash
   venv\Scripts\activate
   ```

   On macOS and Linux:
   ```bash
   source venv/bin/activate
   ```

5. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

## Environment Setup

1. **Create a .env file in the project root:**

   ```bash
   touch .env
   ```

2. **Add the following environment variables:**

   ```env
   # Database Configuration
   DATABASE_URL=postgresql://user:password@localhost:5432/db_name

   # JWT Configuration
   SECRET_KEY=your_secret_key_here
   ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=30
   REFRESH_TOKEN_EXPIRE_DAYS=7

   # Server Configuration
   HOST=0.0.0.0
   PORT=8000
   ```

## Database Setup

1. **Install PostgreSQL:**
   - Follow the installation guide for your OS from [PostgreSQL Downloads](https://www.postgresql.org/download/)

2. **Create a new database:**
   ```bash
   psql -U postgres
   CREATE DATABASE your_database_name;
   ```

3. **Run database migrations:**
   ```bash
   python migrate.py
   ```

## Usage

1. **Run the FastAPI development server:**

   ```bash
   python run.py
   ```

   The API will be accessible at [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

2. **Access the API documentation:**

   - Swagger UI: [http://127.0.0.1:8000/docs/](http://127.0.0.1:8000/docs/)
   - ReDoc: [http://127.0.0.1:8000/redoc/](http://127.0.0.1:8000/redoc/)

## Error Handling

The API implements standardized error responses:

- **400 Bad Request**: Invalid input data
- **401 Unauthorized**: Invalid or missing authentication
- **403 Forbidden**: Insufficient permissions
- **404 Not Found**: Resource not found
- **422 Unprocessable Entity**: Validation error
- **500 Internal Server Error**: Server-side error

Error responses follow this format:
```json
{
    "detail": {
        "message": "Error description",
        "code": "ERROR_CODE"
    }
}
```

## Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

## License

This project is licensed under the [MIT License](LICENSE).