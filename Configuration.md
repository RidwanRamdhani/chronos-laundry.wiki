### Environment Variables

Create a `.env` file in the `backend` directory:

```env
# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=chronos_laundry

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production

# Server Configuration
PORT=8080
GIN_MODE=release  # Use 'debug' for development
```

### Frontend Configuration

Update API endpoint in JavaScript files if needed:

```javascript
// Example: js/config.js (create if needed)
const API_BASE_URL = 'http://localhost:8080/api';
```