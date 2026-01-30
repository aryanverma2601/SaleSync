# SaleSync

SaleSync is a comprehensive point-of-sale (POS) and retail management platform. It provides an integrated backend API and modern frontend UI for managing sales, inventory, employees, and branch operations.

## Project Structure

```
├── backend/        # Spring Boot POS backend API
├── frontend/       # Vite + React POS UI
├── .gitignore      # Git exclusions
├── LICENSE         # MIT License
└── README.md       # This file
```

## Stack Overview

### Backend
- **Framework**: Spring Boot
- **Language**: Java
- **Build Tool**: Maven
- **Database**: Configured via `application.yml`
- **Key Features**:
  - JWT-based authentication & authorization
  - Role-based access control (Admin, Store Manager, Branch Manager, Cashier)
  - Product, Category, Branch, and Employee management
  - Order processing and payment handling
  - Shift reports and analytics

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Package Manager**: pnpm
- **UI Library**: Shadcn/ui (Radix UI + Tailwind CSS)
- **State Management**: Redux Toolkit
- **Key Features**:
  - Role-based dashboard layouts
  - POS order creation interface
  - Real-time analytics and reporting
  - Branch and employee management
  - Inventory tracking

## Installation

### Prerequisites
- Java 11+ (for backend)
- Node.js 16+ (for frontend)
- Maven (for backend build)
- pnpm (for frontend)

### Backend Setup

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

Backend runs on `http://localhost:8080` by default.

### Frontend Setup

```bash
cd frontend
pnpm install
pnpm dev
```

Frontend dev server runs on `http://localhost:5173` by default.

## Usage

1. **Start the backend** – Follow backend setup above
2. **Start the frontend** – Follow frontend setup above
3. **Access the application** – Open your browser to `http://localhost:5173`
4. **Login** – Use credentials for the appropriate role (see backend docs for defaults)

## API Documentation

The backend API exposes endpoints for:
- Authentication (`/api/auth/*`)
- Users & Employees (`/api/users/*`, `/api/employees/*`)
- Products & Categories (`/api/products/*`, `/api/categories/*`)
- Orders & Payments (`/api/orders/*`, `/api/payments/*`)
- Analytics (`/api/admin-dashboard/*`, `/api/analytics/*`)
- Branch & Store Management (`/api/branches/*`, `/api/stores/*`)

For detailed endpoint documentation, see `backend/README.md` or use Swagger UI (if configured).

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes and commit: `git commit -am 'Add feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a pull request

Please ensure:
- Code follows project conventions
- Tests pass locally
- Commit messages are clear and descriptive

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Contact

For questions or support, contact the SaleSync team or open an issue on GitHub.

---

**Repository**: https://github.com/aryanverma2601/SaleSync.git

