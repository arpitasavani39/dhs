# Database Setup Instructions

## Issue Fixed
The login API was returning a 500 Internal Server Error due to database connection issues. The error was:
```
SequelizeAccessDeniedError: Access denied for user 'root'@'localhost' (using password: YES)
```

## Solution Applied

1. **Enhanced Error Handling**: Updated the login controller to handle database connection errors gracefully
2. **Better Error Messages**: Added specific error handling for different database connection issues
3. **Database Configuration**: Improved the Sequelize configuration with connection pooling and retry logic

## Setup Steps

### 1. Create Environment File
Create a `.env` file in the `dhs-back-end` directory with the following content:

```env
# Database Configuration
DB_USERNAME=root
DB_PASSWORD=password
DB_NAME=dhs_development
DB_HOST=localhost
DB_PORT=3306

# Alternative naming for MySQL2 (if needed)
DB_USER=root

# Server Configuration
NODE_ENV=development
PORT=3001

# Frontend URL
FRONTEND_URL=http://localhost:3000

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_REFRESH_SECRET=your-super-secret-refresh-jwt-key-change-this-in-production
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Email Configuration (for OTP and notifications)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
EMAIL_FROM=noreply@legresca.com

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### 2. Database Setup
Run the database setup script:
```bash
node setup-database.js
```

Or manually:
1. Start MySQL server
2. Create database: `CREATE DATABASE dhs_development;`
3. Run migrations: `npx sequelize-cli db:migrate`

### 3. Test the API
Start the server:
```bash
npm start
```

Test the login endpoint:
```bash
curl -X POST http://localhost:3001/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"emailOrPhone": "test@example.com", "password": "password123"}'
```

## Error Handling Improvements

The login API now returns proper HTTP status codes:
- **503 Service Unavailable**: Database connection issues
- **400 Bad Request**: Invalid input or missing fields
- **401 Unauthorized**: Invalid credentials
- **404 Not Found**: User not found
- **403 Forbidden**: Account not active

## Troubleshooting

### Database Connection Issues
1. **Access Denied**: Check MySQL username/password
2. **Connection Refused**: Ensure MySQL server is running
3. **Host Not Found**: Verify database host configuration

### Common Solutions
1. **Reset MySQL Password**:
   ```bash
   mysql -u root -p
   ALTER USER 'root'@'localhost' IDENTIFIED BY 'password';
   ```

2. **Check MySQL Status**:
   ```bash
   # Windows
   net start mysql
   
   # Linux/Mac
   sudo systemctl start mysql
   ```

3. **Verify Database Exists**:
   ```sql
   SHOW DATABASES;
   USE dhs_development;
   SHOW TABLES;
   ```

## Files Modified
- `src/controllers/authController.js` - Enhanced error handling
- `src/database/config/config.json` - Added connection pooling and retry logic
- `setup-database.js` - New database setup script
