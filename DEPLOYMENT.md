# PAFT System Deployment Guide

## 🚀 Production Deployment

### Frontend Deployment (Vercel/Netlify)

#### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Set environment variables:
   ```
   NEXT_PUBLIC_API_URL=https://your-backend-domain.com/api
   ```
3. Deploy automatically on push to main branch

#### Netlify
1. Connect GitHub repository
2. Build settings:
   - Build command: `npm run build`
   - Publish directory: `.next`
3. Environment variables: Same as Vercel

### Backend Deployment

#### Railway (Recommended)
1. Connect GitHub repository
2. Set environment variables:
   ```
   PORT=3001
   DB_HOST=your-mysql-host
   DB_PORT=3306
   DB_USERNAME=your-db-user
   DB_PASSWORD=your-db-password
   DB_DATABASE=paft_cms
   JWT_SECRET=your-production-jwt-secret
   JWT_EXPIRATION=1d
   ```
3. Deploy automatically

#### DigitalOcean App Platform
1. Create new app from GitHub
2. Configure environment variables
3. Set up MySQL database
4. Deploy

### Database Setup

#### Production MySQL
1. Create database: `paft_cms`
2. Run the application (TypeORM will create tables automatically)
3. Run seed scripts to create admin user:
   ```bash
   npm run start:prod
   # In another terminal:
   npx ts-node src/seeds/set-abdelrahman-super-admin.ts
   npx ts-node src/seeds/update-abdelrahman-password.ts
   ```

## 🔒 Security Checklist

- [ ] Change JWT_SECRET to a strong random string
- [ ] Use strong database passwords
- [ ] Enable HTTPS for both frontend and backend
- [ ] Set up proper CORS configuration
- [ ] Enable database SSL connections
- [ ] Set up monitoring and logging
- [ ] Configure backup strategy

## 📊 Monitoring

### Recommended Tools
- **Frontend**: Vercel Analytics, Google Analytics
- **Backend**: Railway metrics, Winston logs
- **Database**: MySQL monitoring tools
- **Uptime**: UptimeRobot, Pingdom

## 🔄 CI/CD Pipeline

The project is configured for automatic deployment:
- Push to `main` branch triggers production deployment
- Environment variables are managed through hosting platform
- Database migrations run automatically via TypeORM

## 📝 Environment Variables Reference

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:3001/api  # Development
NEXT_PUBLIC_API_URL=https://api.paft.com/api  # Production
```

### Backend (.env)
```
PORT=3001
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_password
DB_DATABASE=paft_cms
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRATION=1d
```

## 🆘 Troubleshooting

### Common Issues
1. **Database Connection**: Check host, port, credentials
2. **CORS Errors**: Configure allowed origins in main.ts
3. **JWT Issues**: Verify secret matches between services
4. **Build Failures**: Check Node.js version compatibility

### Support
For deployment issues, check the logs and ensure all environment variables are properly configured.