# PAFT Plastic Pallets System

Complete web application system for PAFT, a leading manufacturer of premium plastic pallets in Egypt.

## 🏢 About PAFT

PAFT specializes in durable, eco-friendly, and cost-effective logistics solutions for various industries including:
- Industrial logistics
- Pharmaceutical industry
- Food industry
- Export operations

**Founded**: 2010 | **Employees**: 50+ | **Certifications**: ISO 9001, ISO 14001, HACCP

## 🏗️ System Architecture

This repository contains two main applications:

```
/
├── paft-system/           # Next.js Frontend Application
├── paft-system-backend/   # NestJS Backend API
└── .kiro/                # Development configuration
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- MySQL 8.0+
- npm or yarn

### 1. Clone the Repository
```bash
git clone https://github.com/bdhtrk94-cmyk/PAFT.git
cd PAFT
```

### 2. Setup Backend
```bash
cd paft-system-backend
npm install
cp .env.example .env
# Configure your database settings in .env
npm run create:data  # Create initial database data
npm run start:dev
```

### 3. Setup Frontend
```bash
cd ../paft-system
npm install
cp .env.example .env.local
# Configure API URL in .env.local
npm run dev
```

### 4. Access the Application
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001/api
- **Admin Dashboard**: http://localhost:3000/admin

## 🔐 Default Admin Access

- **Email**: `Abdelrahman@gmail.com`
- **Password**: `admin123`
- **Role**: Super Admin

## 🛠️ Technology Stack

### Frontend
- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **Maps**: Leaflet with React Leaflet
- **Icons**: Lucide React

### Backend
- **Framework**: NestJS 11
- **Language**: TypeScript 5
- **Database**: MySQL with TypeORM
- **Authentication**: JWT with Passport.js
- **Security**: Helmet, bcrypt, rate limiting

## 📋 Features

### Customer Features
- Product catalog browsing
- Company information and journey
- Market coverage with interactive maps
- Contact forms and quote requests
- Shopping cart functionality

### Admin Features
- User management with role-based access
- Product catalog management
- Site content management
- Order processing
- Dashboard analytics

## 🔒 Security

- JWT-based authentication
- Role-based authorization (User, Admin, Super Admin)
- Password hashing with bcrypt
- Rate limiting and input validation
- Protected admin routes

## 📱 Responsive Design

The application is fully responsive and optimized for:
- Desktop computers
- Tablets
- Mobile devices

## 🌍 Deployment

Both applications are ready for deployment on:
- **Frontend**: Vercel, Netlify, or any static hosting
- **Backend**: Railway, Heroku, DigitalOcean, or any Node.js hosting

## 📄 License

This project is proprietary software owned by PAFT.

## 🤝 Contributing

This is a private project. For any questions or support, please contact the development team.

---

**PAFT Plastic Pallets System** - Premium quality plastic pallets for industrial applications.

## 🚀 Development Commands

### Backend Commands
```bash
cd paft-system-backend

# Development
npm run start:dev    # Start development server
npm run start:debug  # Start with debug mode
npm run build        # Build for production
npm run start:prod   # Start production server

# Database Operations
npm run create:data     # Create initial seed data
npm run show:data       # Display all database data
npm run show:tables     # Show all database tables
npm run describe:tables # Describe table structures

# Testing
npm run test         # Run unit tests
npm run test:cov     # Run tests with coverage
npm run test:e2e     # Run end-to-end tests

# Code Quality
npm run lint         # Run ESLint with auto-fix
npm run format       # Format code with Prettier
```

### Frontend Commands
```bash
cd paft-system

# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
```

## 📊 Database Structure

### Tables
- **users**: User accounts with role-based access
- **products**: Product catalog with 6 categories (Standard, Euro, Heavy Duty, Lightweight, Export, Specialized)
- **orders**: Order management system
- **order_items**: Order line items
- **pages**: CMS pages content
- **site_content**: Dynamic site content

### Sample Data
- 2 Users (1 Super Admin, 1 Regular user)
- 6 Products across all categories
- 3 CMS Pages
- 3 Site content items

## 🔧 Environment Variables

### Backend (.env)
```env
PORT=3001
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
DB_DATABASE=paft_cms
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRATION=1d
```

### Frontend (.env.local)
```env
NEXT_PRIVATE_TURBO=false
FAST_REFRESH=false
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

## 📡 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)

### Orders
- `GET /api/orders` - Get user orders
- `POST /api/orders` - Create new order
- `GET /api/orders/:id` - Get order details
- `PUT /api/orders/:id/status` - Update order status (Admin)

### Admin
- `GET /api/admin/users` - Get all users (Admin)
- `GET /api/admin/dashboard` - Dashboard statistics (Admin)

### Pages & Content
- `GET /api/pages` - Get all pages
- `GET /api/site-content` - Get site content
- `POST /api/pages` - Create page (Admin)
- `PUT /api/site-content/:id` - Update content (Admin)

## 🎯 Product Categories

1. **Standard Pallets**: General-purpose plastic pallets for various industries
2. **Euro Pallets**: European standard size pallets for international shipping
3. **Heavy Duty**: High-capacity pallets for heavy industrial applications
4. **Lightweight**: Cost-effective pallets for lighter loads
5. **Export Pallets**: Specialized pallets designed for export operations
6. **Specialized**: Custom pallets for specific industry requirements

## 🌍 Market Coverage

PAFT serves various markets across Egypt and internationally:
- Industrial logistics companies
- Pharmaceutical manufacturers
- Food processing facilities
- Export/import businesses
- Warehousing and distribution centers

## 📈 Business Information

- **Founded**: 2010
- **Employees**: 50+
- **Certifications**: ISO 9001, ISO 14001, HACCP
- **Product Range**: Plastic pallets with capacities from 1000kg to 3000kg
- **Business Hours**: Sunday - Thursday, 9:00 AM - 6:00 PM (Egypt timezone)

## 🔍 Additional Resources

- **Separate Repositories**:
  - Backend: https://github.com/Tarqumi/Paft-System-backend
  - Frontend: https://github.com/Tarqumi/PAFT_System
- **Documentation**: Check the `/docs` folder for additional setup guides
- **API Documentation**: Available at `/api/docs` when backend is running