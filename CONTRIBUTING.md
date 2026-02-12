# Contributing to PAFT Plastic Pallets System

Thank you for your interest in contributing to the PAFT system! This document provides guidelines for contributing to this project.

## 🚀 Getting Started

1. Fork the repository
2. Clone your fork locally
3. Create a new branch for your feature/fix
4. Make your changes
5. Test your changes thoroughly
6. Submit a pull request

## 📋 Development Setup

### Prerequisites
- Node.js 18+
- MySQL 8.0+
- Git

### Local Development
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/paft-plastic-pallets-system.git
cd paft-plastic-pallets-system

# Setup backend
cd paft-system-backend
npm install
cp .env.example .env
# Configure your .env file
npm run start:dev

# Setup frontend (in another terminal)
cd ../paft-system
npm install
cp .env.example .env.local
# Configure your .env.local file
npm run dev
```

## 🎯 Code Style

### Frontend (Next.js/TypeScript)
- Use TypeScript for all new code
- Follow React best practices
- Use Tailwind CSS for styling
- Components should be PascalCase
- Use meaningful variable names

### Backend (NestJS/TypeScript)
- Follow NestJS conventions
- Use TypeScript decorators appropriately
- Implement proper error handling
- Write unit tests for new features
- Use DTOs for data validation

## 🧪 Testing

### Frontend
```bash
cd paft-system
npm run test        # Run tests
npm run lint        # Check code style
```

### Backend
```bash
cd paft-system-backend
npm run test        # Unit tests
npm run test:e2e    # End-to-end tests
npm run lint        # Check code style
```

## 📝 Commit Guidelines

Use conventional commit messages:
- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation changes
- `style:` Code style changes
- `refactor:` Code refactoring
- `test:` Test additions/modifications
- `chore:` Maintenance tasks

Example:
```
feat: add user role management to admin dashboard
fix: resolve authentication token expiration issue
docs: update API documentation for user endpoints
```

## 🔍 Pull Request Process

1. Ensure your code follows the project's coding standards
2. Update documentation if needed
3. Add tests for new functionality
4. Ensure all tests pass
5. Update the README if necessary
6. Submit a detailed pull request description

## 🐛 Bug Reports

When reporting bugs, please include:
- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, Node version, etc.)
- Screenshots if applicable

## 💡 Feature Requests

For new features:
- Describe the feature clearly
- Explain the use case
- Consider the impact on existing functionality
- Provide mockups or examples if helpful

## 📞 Contact

For questions or discussions:
- Create an issue for bugs or feature requests
- Contact the development team for urgent matters

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.