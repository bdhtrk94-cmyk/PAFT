# PAFT Plastic Pallets System - Backend API

RESTful API service built with NestJS for the PAFT plastic pallets management system.

## 🚀 Features

- **RESTful API**: Complete CRUD operations for all entities
- **Authentication**: JWT-based authentication with Passport.js
- **Authorization**: Role-based access control (User, Admin, Super Admin)
- **Database**: MySQL with TypeORM for data persistence
- **Security**: Helmet, bcrypt, rate limiting, and input validation
- **Logging**: Winston logger with file and console outputs
- **Documentation**: Auto-generated API documentation

## 🛠️ Tech Stack

- **Framework**: NestJS 11
- **Language**: TypeScript 5
- **Database**: MySQL with TypeORM
- **Authentication**: Passport.js with JWT and Local strategies
- **Security**: Helmet, bcrypt, throttling
- **Logging**: Winston with nest-winston
- **Testing**: Jest with coverage support

## 📦 Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Create environment file:
   ```bash
   cp .env.example .env
   ```

4. Configure environment variables in `.env`:
   ```
   PORT=3001
   DB_HOST=localhost
   DB_PORT=3306
   DB_USERNAME=root
   DB_PASSWORD=your_password
   DB_DATABASE=paft_cms
   JWT_SECRET=your_jwt_secret
   JWT_EXPIRATION=1d
   ```

5. Set up the database:
   ```bash
   # Create MySQL database
   mysql -u root -p
   CREATE DATABASE paft_cms;
   ```

## 🚀 Development

Start the development server:
```bash
npm run start:dev
```

The API will be available at `http://localhost:3001/api`

## 🏗️ Build & Production

```bash
# Build
npm run build

# Start production server
npm run start:prod
```

## 🧪 Testing

```bash
# Unit tests
npm run test

# Test coverage
npm run test:cov

# End-to-end tests
npm run test:e2e
```

## 📁 Project Structure

```
src/
├── auth/               # Authentication module
├── users/              # User management
├── products/           # Product catalog
├── orders/             # Order processing
├── pages/              # CMS pages
├── site-content/       # Site content management
├── admin/              # Admin operations
├── common/             # Shared utilities
└── seeds/              # Database seeding scripts
```

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `GET /api/auth/profile` - Get user profile

### Admin (Protected)
- `GET /api/admin/users` - Get all users
- `POST /api/admin/users` - Create new user
- `PATCH /api/admin/users/:id/role` - Update user role
- `DELETE /api/admin/users/:id` - Delete user

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create product (Admin only)
- `PATCH /api/products/:id` - Update product (Admin only)
- `DELETE /api/products/:id` - Delete product (Admin only)

## 👤 Default Admin Account

After running the setup scripts:
- **Email**: `Abdelrahman@gmail.com`
- **Password**: `admin123`
- **Role**: `super_admin`

## 🔒 Security Features

- JWT token authentication
- Password hashing with bcrypt
- Rate limiting (30 requests per minute)
- Input validation and sanitization
- Role-based access control
- Protected admin endpoints

## 📄 License

This project is proprietary software owned by PAFT.