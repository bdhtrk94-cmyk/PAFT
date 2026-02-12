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
git clone <repository-url>
cd paft-system
```

### 2. Setup Backend
```bash
cd paft-system-backend
npm install
cp .env.example .env
# Configure your database settings in .env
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
- **Framework**: Next.js 16 with App Router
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