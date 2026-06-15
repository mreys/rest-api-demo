# Order Management REST API

A containerized REST API application for managing orders with role-based access control. Built with FastAPI, SQLAlchemy, and SQLite.

> **Note**: This branch (`azure-deployment`) is configured for Azure Container Apps deployment. For local Docker deployment, see the `main` branch.

## Features

- **RESTful API** with automatic OpenAPI documentation
- **Role-based access control** (Customer and Shop Owner roles)
- **JWT authentication** for secure access
- **SQLite database** for data persistence
- **Docker containerization** for easy deployment
- **Comprehensive order management**:
  - Place orders (all authenticated users)
  - View orders (all authenticated users)
  - Update order status (shop owners only)
  - Delete orders (shop owners only)

## API Endpoints

### Authentication
- `POST /register` - Register a new user (customer or shop_owner)
- `POST /login` - Login and receive JWT access token

### Orders
- `POST /orders` - Create a new order (authenticated users)
- `GET /orders` - Get all orders (authenticated users)
- `GET /orders/{order_id}` - Get specific order (authenticated users)
- `PATCH /orders/{order_id}` - Update order status (shop owners only)
- `DELETE /orders/{order_id}` - Delete order (shop owners only)

### Health
- `GET /` - API information
- `GET /health` - Health check endpoint

## Deployment Options

### Azure Deployment (Recommended for Production)

For deploying to Azure Container Apps, see the comprehensive [Azure Deployment Guide](AZURE_DEPLOYMENT.md).

**Quick Azure Deployment:**
```bash
./deploy-azure.sh
```

This will automatically:
- Create Azure resources (Resource Group, Container Registry, Container Apps)
- Build and deploy the application
- Configure auto-scaling and monitoring
- Provide the application URL

### Local Docker Deployment (Development)

**Prerequisites:**
- Docker
- Docker Compose

**Running Locally:**

1. Clone the repository:
```bash
git clone <repository-url>
cd rest-api-demo
git checkout main  # Use main branch for local deployment
```

2. Start the application:
```bash
docker-compose up -d
```

3. The API will be available at `http://localhost:8000`

4. Access the interactive API documentation:
   - Swagger UI: `http://localhost:8000/docs`
   - ReDoc: `http://localhost:8000/redoc`

**Stopping the Application:**

```bash
docker-compose down
```

To remove volumes (including database):
```bash
docker-compose down -v
```

## Usage Examples

### 1. Register a Shop Owner

```bash
curl -X POST "http://localhost:8000/register" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "shop_admin",
    "password": "secure_password",
    "role": "shop_owner"
  }'
```

### 2. Register a Customer

```bash
curl -X POST "http://localhost:8000/register" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "customer1",
    "password": "customer_pass",
    "role": "customer"
  }'
```

### 3. Login

```bash
curl -X POST "http://localhost:8000/login" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "customer1",
    "password": "customer_pass"
  }'
```

Response:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

### 4. Create an Order

```bash
curl -X POST "http://localhost:8000/orders" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "customer_name": "John Doe",
    "customer_email": "john@example.com",
    "product_name": "Laptop",
    "quantity": 1,
    "total_price": 999.99
  }'
```

### 5. Get All Orders

```bash
curl -X GET "http://localhost:8000/orders" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 6. Get Specific Order

```bash
curl -X GET "http://localhost:8000/orders/1" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 7. Update Order Status (Shop Owner Only)

```bash
curl -X PATCH "http://localhost:8000/orders/1" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer SHOP_OWNER_TOKEN" \
  -d '{
    "status": "processing"
  }'
```

Available statuses: `pending`, `processing`, `completed`, `cancelled`

### 8. Delete Order (Shop Owner Only)

```bash
curl -X DELETE "http://localhost:8000/orders/1" \
  -H "Authorization: Bearer SHOP_OWNER_TOKEN"
```

## Project Structure

```
rest-api-demo/
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI application and endpoints
│   ├── models.py        # SQLAlchemy database models
│   ├── schemas.py       # Pydantic schemas for validation
│   ├── database.py      # Database configuration
│   └── auth.py          # Authentication and authorization
├── data/                # SQLite database storage (created at runtime)
├── Dockerfile           # Container image definition
├── docker-compose.yml   # Multi-container orchestration
├── requirements.txt     # Python dependencies
├── .dockerignore       # Docker build exclusions
├── .gitignore          # Git exclusions
└── README.md           # This file
```

## Order Status Flow

```
pending → processing → completed
   ↓
cancelled
```

## Security Notes

⚠️ **Important for Production:**

1. Change the `SECRET_KEY` in `docker-compose.yml` to a strong, random value
2. Use environment variables for sensitive configuration
3. Enable HTTPS/TLS for production deployments
4. Implement rate limiting
5. Add input validation and sanitization
6. Consider using PostgreSQL instead of SQLite for production

## Development

### Running Locally (without Docker)

1. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the application:
```bash
uvicorn app.main:app --reload
```

### Running Tests

```bash
# Install test dependencies
pip install pytest pytest-asyncio httpx

# Run tests
pytest
```

## Database Schema

### Orders Table
- `id` (Integer, Primary Key)
- `customer_name` (String)
- `customer_email` (String)
- `product_name` (String)
- `quantity` (Integer)
- `total_price` (Float)
- `status` (Enum: pending, processing, completed, cancelled)
- `created_at` (DateTime)
- `updated_at` (DateTime)

### Users Table
- `id` (Integer, Primary Key)
- `username` (String, Unique)
- `hashed_password` (String)
- `role` (String: customer, shop_owner)

## Technologies Used

- **FastAPI** - Modern, fast web framework for building APIs
- **SQLAlchemy** - SQL toolkit and ORM
- **SQLite** - Lightweight database
- **Pydantic** - Data validation using Python type annotations
- **JWT** - JSON Web Tokens for authentication
- **Docker** - Containerization platform
- **Uvicorn** - ASGI server

## License

MIT License

## Support

For issues and questions, please open an issue in the repository.