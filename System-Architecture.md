Berikut merupakan arsitektur dari aplikasi ini.

```
chronos-laundry/
├── backend/                    # Go backend application
│   ├── cmd/
│   │   └── main.go            # Application entry point
│   ├── config/
│   │   └── database.go        # Database configuration
│   ├── controllers/           # HTTP request handlers
│   │   ├── auth_controller.go
│   │   ├── service_price_controller.go
│   │   └── transaction_controller.go
│   ├── middlewares/           # HTTP middlewares
│   │   └── auth_middleware.go
│   ├── models/                # Data models
│   │   ├── admin.go
│   │   ├── service_price.go
│   │   ├── transaction.go
│   │   ├── transaction_item.go
│   │   └── transaction_history.go
│   ├── repositories/          # Data access layer
│   │   ├── admin_repository.go
│   │   ├── service_price_repository.go
│   │   ├── transaction_repository.go
│   │   └── transaction_history_repository.go
│   ├── routes/                # Route definitions
│   │   ├── router.go
│   │   ├── auth_routes.go
│   │   ├── service_price_routes.go
│   │   └── transaction_routes.go
│   ├── services/              # Business logic layer
│   │   ├── auth_service.go
│   │   ├── service_price_service.go
│   │   └── transaction_service.go
│   ├── utils/                 # Utility functions
│   │   ├── jwt.go
│   │   ├── password.go
│   │   ├── response.go
│   │   └── transcation_code.go
│   ├── go.mod                 # Go module definition
│   └── go.sum                 # Go dependencies checksum
│
├── frontend/frontend/         # Vite frontend application
│   ├── pages/                 # HTML pages
│   │   ├── dashboard.html
│   │   ├── login.html
│   │   ├── transactions.html
│   │   ├── transaction-create.html
│   │   ├── transaction-detail.html
│   │   ├── transaction-update.html
│   │   ├── service-prices.html
│   │   ├── service-price-create.html
│   │   ├── service-price-update.html
│   │   └── tracking.html
│   ├── js/                    # JavaScript modules
│   │   ├── dashboard.js
│   │   ├── login.js
│   │   ├── transactions.js
│   │   ├── transaction-create.js
│   │   ├── transaction-detail.js
│   │   ├── transaction-update.js
│   │   ├── service-prices.js
│   │   ├── service-price-create.js
│   │   ├── service-price-update.js
│   │   ├── tracking.js
│   │   └── layout.js
│   ├── layouts/
│   │   └── layout.html        # Shared layout template
│   ├── src/
│   │   ├── main.js            # Application entry point
│   │   ├── style.css          # Global styles
│   │   └── layout.css         # Layout styles
│   ├── public/                # Static assets
│   │   └── images/
│   ├── package.json           # Node dependencies
│   └── index.html             # Main HTML file
│
├── .gitignore                 # Git ignore rules
└── README.md                  # This file
```


## Frontend
- Berjalan di browser
- Menggunakan HTML + Bootstrap untuk UI
- Menggunakan JavaScript untuk konsumsi API
- Tidak menyimpan data sensitif
- Admin login disimpan dengan JWT di LocalStorage

## Backend
* Dibangun dengan Go
* Menggunakan Gin untuk routing
* Menyediakan endpoint:
1. Admin login
2. CRUD service price
3. CRUD transaksi
4. Public tracking

## Database
Menyimpan data:
* Admin
* Laundry service price
* Transaksi
* Status history