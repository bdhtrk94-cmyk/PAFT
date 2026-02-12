# Project Structure

## Repository Organization

The repository contains two main applications in separate directories:

```
/
├── paft-system/           # Next.js frontend application
├── paft-system-backend/   # NestJS backend API
└── .kiro/                # Kiro configuration and steering files
```

## Frontend Structure (paft-system/)

### App Router Architecture
```
src/app/
├── layout.tsx             # Root layout with providers
├── page.tsx              # Homepage
├── globals.css           # Global styles
├── admin/                # Admin dashboard pages
│   ├── page.tsx          # Admin overview
│   ├── products/         # Product management
│   ├── pages/            # Page content management
│   └── site-content/     # Site content management
├── about/                # Company information
├── contact/              # Contact form
├── products/             # Product catalog
│   ├── page.tsx          # Product listing
│   └── [category]/       # Category-specific pages
├── shop/                 # E-commerce functionality
│   ├── page.tsx          # Shop listing
│   └── [id]/             # Individual product pages
└── company/              # Company-related pages
    └── markets/          # Market coverage with maps
```

### Component Organization
```
src/components/
├── admin/                # Admin-specific components
├── auth/                 # Authentication components
├── maps/                 # Map-related components
├── shop/                 # E-commerce components
└── [ComponentName].tsx   # Shared components (PascalCase)
```

### Supporting Directories
```
src/
├── context/              # React context providers
│   ├── AuthContext.tsx   # Authentication state
│   └── CartContext.tsx   # Shopping cart state
├── lib/                  # Utility functions and data
│   ├── data.ts           # Static data (products, company info)
│   ├── constants.ts      # Application constants
│   ├── colors.ts         # Color definitions
│   └── utils.ts          # Helper functions
├── types/                # TypeScript type definitions
│   └── index.ts          # Shared interfaces
└── hooks/                # Custom React hooks (currently empty)
```

## Backend Structure (paft-system-backend/)

### NestJS Module Architecture
```
src/
├── main.ts               # Application entry point
├── app.module.ts         # Root module
├── app.controller.ts     # Root controller
├── app.service.ts        # Root service
├── auth/                 # Authentication module
├── users/                # User management module
├── products/             # Product management module
├── orders/               # Order processing module
├── pages/                # CMS pages module
├── site-content/         # Site content management
├── common/               # Shared utilities and guards
└── seeds/                # Database seeding scripts
```

### Configuration Files
```
paft-system-backend/
├── nest-cli.json         # NestJS CLI configuration
├── .env                  # Environment variables
├── .prettierrc           # Code formatting rules
├── eslint.config.mjs     # Linting configuration
└── logs/                 # Application logs
    ├── combined.log      # All logs
    └── error.log         # Error logs only
```

## Naming Conventions

### Files and Directories
- **Components**: PascalCase (e.g., `ProductCard.tsx`)
- **Pages**: lowercase with hyphens (e.g., `about/page.tsx`)
- **Utilities**: camelCase (e.g., `utils.ts`)
- **Types**: camelCase files, PascalCase interfaces
- **Directories**: lowercase with hyphens for routes, camelCase for modules

### Code Conventions
- **React Components**: PascalCase with default exports
- **Interfaces**: PascalCase with descriptive names
- **Functions**: camelCase
- **Constants**: UPPER_SNAKE_CASE
- **CSS Classes**: Tailwind utility classes

## Import Patterns

### Frontend
- Use `@/` alias for src directory imports
- Relative imports for same-directory files
- Group imports: external libraries, internal modules, relative imports

### Backend
- Use relative imports within modules
- Absolute imports for cross-module dependencies
- Follow NestJS dependency injection patterns

## Key Architectural Patterns

### Frontend
- **App Router**: File-based routing with layout hierarchy
- **Context Providers**: Global state management for auth and cart
- **Component Composition**: Reusable components with props
- **Static Data**: Centralized in `lib/data.ts` for easy management

### Backend
- **Module-based Architecture**: Feature modules with controllers, services, entities
- **Dependency Injection**: NestJS IoC container
- **Guard-based Security**: Authentication and authorization guards
- **Entity-Service-Controller**: Standard NestJS pattern