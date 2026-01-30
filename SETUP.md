# SaleSync Setup Guide

This guide provides detailed instructions for setting up the SaleSync POS system locally.

## System Requirements

### For Backend
- **Java**: JDK 11 or later
- **Maven**: 3.6.0 or later
- **Database**: MySQL 5.7+ or PostgreSQL 10+
- **RAM**: Minimum 2GB

### For Frontend
- **Node.js**: 16.x or later
- **npm/pnpm**: Latest version
- **RAM**: Minimum 1GB

## Step-by-Step Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aryanverma2601/SaleSync.git
cd SaleSync
```

### 2. Backend Setup

#### Install Java & Maven
- **Mac**: `brew install openjdk@11 maven`
- **Windows**: Download from [Java.com](https://www.oracle.com/java/technologies/downloads/) and [Maven](https://maven.apache.org/download.cgi)
- **Linux**: `sudo apt-get install openjdk-11-jdk maven`

#### Configure Database
1. Create a new database:
   ```sql
   CREATE DATABASE salessync_db;
   ```

2. Update `backend/src/main/resources/application.yml`:
   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://localhost:3306/salessync_db
       username: root
       password: your_password
   ```

#### Build & Run
```bash
cd backend
mvn clean install
mvn spring-boot:run
```

The backend API will be available at `http://localhost:8080`

### 3. Frontend Setup

#### Install Node Dependencies
```bash
cd frontend
pnpm install
```
(or use `npm install` if pnpm is not installed)

#### Configure API Endpoint
Update `frontend/src/utils/api.js`:
```javascript
const API_BASE_URL = 'http://localhost:8080/api';
```

#### Run Development Server
```bash
pnpm dev
```

The frontend will be available at `http://localhost:5173`

## Default Credentials

After initial setup, use the following test credentials:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@salessync.com | Admin@123 |
| Store Manager | store@salessync.com | Store@123 |
| Branch Manager | branch@salessync.com | Branch@123 |
| Cashier | cashier@salessync.com | Cashier@123 |

*Note: Change these credentials immediately after first login.*

## Development Workflow

### Backend Development
1. Make changes in `backend/src/`
2. Run tests: `mvn test`
3. Rebuild: `mvn clean package`
4. Restart the application

### Frontend Development
1. Make changes in `frontend/src/`
2. Hot reload is automatic during `pnpm dev`
3. Run linting: `pnpm lint`
4. Build for production: `pnpm build`

## Docker (Optional)

Build Docker images:
```bash
# Backend
cd backend
docker build -t salessync-backend .

# Frontend
cd frontend
docker build -t salessync-frontend .
```

Run with Docker Compose:
```bash
docker-compose -f backend/docker-compose.yml up
```

## Troubleshooting

### Backend Won't Start
- Ensure Java is installed: `java -version`
- Check Maven: `mvn -version`
- Verify database connection in `application.yml`
- Check logs: `backend/logs/application.log`

### Frontend Build Issues
- Clear cache: `rm -rf frontend/node_modules frontend/.pnpm-store`
- Reinstall: `pnpm install`
- Clear Vite cache: `rm -rf frontend/.vite`

### API Connection Failed
- Verify backend is running on port 8080
- Check CORS configuration in `backend/src/main/java/com/zosh/configrations/SecurityConfig.java`
- Ensure firewall isn't blocking port 8080

## Additional Resources

- Backend: See `backend/README.md`
- Frontend: See `frontend/README.md`
- API Documentation: Available at `http://localhost:8080/swagger-ui.html` (if enabled)

## Support

For issues or questions:
1. Check existing GitHub issues
2. Create a new issue with detailed description
3. Include your system info and error logs

Happy coding!
