# Technology Stack

## Frontend (paft-system)

### Core Technologies
- **Framework**: Next.js 16 with App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI Components**: Custom React components with Lucide React icons
- **Maps**: Leaflet with React Leaflet for interactive maps
- **Fonts**: Geist Sans and Geist Mono

### Development Tools
- **Linting**: ESLint with Next.js config
- **Type Checking**: TypeScript with strict mode
- **Build System**: Next.js built-in bundler
- **Package Manager**: npm

## Backend (paft-system-backend)

### Core Technologies
- **Framework**: NestJS 11
- **Language**: TypeScript 5
- **Database**: MySQL with TypeORM
- **Authentication**: Passport.js with JWT and Local strategies
- **Security**: Helmet, bcrypt for password hashing, throttling
- **Logging**: Winston with nest-winston

### Development Tools
- **Testing**: Jest with coverage support
- **Linting**: ESLint with Prettier
- **Build System**: NestJS CLI
- **Package Manager**: npm

## Common Commands

### Frontend Development
```bash
# Development
npm run dev          # Start development server (localhost:3000)
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint

# Directory: paft-system/
```

### Backend Development
```bash
# Development
npm run start:dev    # Start development server with watch mode
npm run start:debug  # Start with debug mode
npm run build        # Build TypeScript to JavaScript
npm run start:prod   # Start production server

# Testing
npm run test         # Run unit tests
npm run test:watch   # Run tests in watch mode
npm run test:cov     # Run tests with coverage
npm run test:e2e     # Run end-to-end tests

# Code Quality
npm run lint         # Run ESLint with auto-fix
npm run format       # Format code with Prettier

# Directory: paft-system-backend/
```

## Environment Configuration

### Frontend (.env.local)
- Next.js environment variables
- API endpoints configuration

### Backend (.env)
- Database connection strings
- JWT secrets
- API keys and external service configurations

## Key Dependencies

### Frontend
- `react` & `react-dom`: UI framework
- `leaflet` & `react-leaflet`: Interactive maps
- `lucide-react`: Icon library
- `@tailwindcss/postcss`: CSS processing

### Backend
- `@nestjs/typeorm`: Database ORM integration
- `@nestjs/jwt` & `@nestjs/passport`: Authentication
- `mysql2`: MySQL database driver
- `class-validator` & `class-transformer`: Data validation
- `winston`: Logging framework