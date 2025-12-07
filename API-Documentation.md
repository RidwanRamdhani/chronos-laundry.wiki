### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/login` | Admin login | No |
| POST | `/api/auth/register` | Admin registration | No |

### Transaction Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/transactions` | Get all transactions | Yes |
| GET | `/api/transactions/:id` | Get transaction by ID | Yes |
| POST | `/api/transactions` | Create new transaction | Yes |
| PUT | `/api/transactions/:id` | Update transaction | Yes |
| DELETE | `/api/transactions/:id` | Delete transaction | Yes |
| GET | `/api/transactions/track/:code` | Track by transaction code | No |

### Service Price Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/service-prices` | Get all service prices | Yes |
| GET | `/api/service-prices/:id` | Get service price by ID | Yes |
| POST | `/api/service-prices` | Create service price | Yes |
| PUT | `/api/service-prices/:id` | Update service price | Yes |
| DELETE | `/api/service-prices/:id` | Delete service price | Yes |

### Request/Response Examples

#### Login Request
```json
POST /api/auth/login
{
  "username": "admin",
  "password": "password123"
}
```

#### Login Response
```json
{
  "status": "success",
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "admin": {
      "id": 1,
      "username": "admin",
      "name": "Administrator"
    }
  }
}
```

#### Create Transaction Request
```json
POST /api/transactions
Authorization: Bearer <token>
{
  "customer_name": "John Doe",
  "customer_phone": "081234567890",
  "items": [
    {
      "service_price_id": 1,
      "quantity": 5,
      "notes": "Extra care for delicate items"
    }
  ]
}
```
