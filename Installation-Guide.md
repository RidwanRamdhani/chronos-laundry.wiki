### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/RidwanRamdhani/chronos-laundry.git
cd chronos-laundry
```

#### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install Go dependencies
go mod download

# Create .env file
cp .env.example .env

# Configure your .env file with database credentials
# Example:
# DB_HOST=localhost
# DB_PORT=3306
# DB_USER=root
# DB_PASSWORD=your_password
# DB_NAME=chronos_laundry
# JWT_SECRET=your_jwt_secret_key
```

#### 3. Database Setup

```bash
# Create database
mysql -u root -p
CREATE DATABASE chronos_laundry;
exit;

# Run migrations (automatic on first run)
# The application will auto-migrate tables on startup
```

#### 4. Database Seeding

The project includes seeders to populate initial data for development and testing.

**Available Seeders:**

1. **Admin Seeder** - Creates default admin account
2. **Service Price Seeder** - Populates service prices for laundry items

**Running Seeders:**

```bash
# Navigate to backend directory
cd backend

# Run Admin Seeder
go run cmd/seeder/admin_seeder/admin.go

# Run Service Price Seeder
go run cmd/seeder/service_price_seeder/service_prices.go
```

**Default Admin Credentials:**
- **Username**: `admin`
- **Password**: `admin123`
- **Email**: `admin@chronos-laundry.com`
- **Full Name**: System Administrator

⚠️ **Important**: To use custom admin credentials, edit the seeder file at [`backend/cmd/seeder/admin_seeder/admin.go`](backend/cmd/seeder/admin_seeder/admin.go:28) before running the seeder. Modify the username, password, email, and full name values as needed.

**Service Price Categories:**

💡 **Tip**: To customize service prices, edit the seeder file at [`backend/cmd/seeder/service_price_seeder/service_prices.go`](backend/cmd/seeder/service_price_seeder/service_prices.go:25) before running the seeder. You can modify prices, add new items, or change service types as needed.

The service price seeder includes:
- **Regular Service** (reguler)
  - Cuci + Setrika (Wash + Iron)
  - Cuci Saja (Wash Only)
  - Setrika Saja (Iron Only)
- **Express Service** (express)
  - Cuci + Setrika (Wash + Iron)
  - Cuci Saja (Wash Only)
  - Setrika Saja (Iron Only)

**Items Covered:**
- Kemeja (Shirt)
- Celana (Pants)
- Jaket (Jacket)
- Selimut (Blanket)
- Sprei (Bed Sheet)

**Seeder Features:**
- ✅ Prevents duplicate entries
- ✅ Automatically checks existing data
- ✅ Safe to run multiple times
- ✅ Provides detailed logging

#### 5. Frontend Setup

```bash
# Navigate to frontend directory
cd ../frontend/frontend

# Install dependencies
npm install

# Configure API endpoint if needed
# Update API_BASE_URL in your JavaScript files
```

### Running the Application

#### Development Mode

**Terminal 1 - Backend:**
```bash
cd backend
go run cmd/main.go
```
Backend will run on `http://localhost:8080`

**Terminal 2 - Frontend:**
```bash
cd frontend/frontend
npm run dev
```
Frontend will run on `http://localhost:5173` (or next available port)

#### Production Build

**Backend:**
```bash
cd backend
go build -o chronos-laundry cmd/main.go
./chronos-laundry
```

**Frontend:**
```bash
cd frontend/frontend
npm run build
npm run preview
```
