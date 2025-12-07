Berikut merupakan cara komponen-komponen dalam aplikasi saling berinteraksi.

Client[Frontend\n(HTML/JS/Vite)] -->|REST API| API[Go Backend\nGin Framework]

API --> DB[(Database)]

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