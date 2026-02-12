# 🚀 رفع مشاريع PAFT على GitHub (مستودعين منفصلين)

## 📁 المستودعات:
- **Backend**: https://github.com/Tarqumi/Paft-System-backend
- **Frontend**: https://github.com/Tarqumi/PAFT_System

---

## 🔧 إعداد Backend (paft-system-backend)

### 1️⃣ الانتقال لمجلد Backend وإعداد Git
```bash
cd paft-system-backend

# إزالة أي git موجود (إذا كان موجود)
rmdir /s /q .git

# إنشاء git جديد
git init
git branch -M main
```

### 2️⃣ إضافة المستودع البعيد
```bash
git remote add origin https://github.com/Tarqumi/Paft-System-backend.git
```

### 3️⃣ إضافة الملفات والرفع
```bash
git add .
git commit -m "Initial commit: PAFT Backend System

🚀 NestJS Backend Features:
- NestJS 11 with TypeScript 5
- MySQL database with TypeORM
- JWT authentication with Passport.js
- Role-based authorization (User, Admin, Super Admin)
- Product, Order, User, Pages, Site Content management
- Winston logging system
- Complete database seeding scripts
- Security: Helmet, bcrypt, rate limiting

📊 Database Structure:
- Users with role-based access
- Products with 6 categories
- Orders and order items
- CMS pages and site content
- Complete seed data included

🔐 Default Admin:
- Email: Abdelrahman@gmail.com
- Password: admin123
- Role: Super Admin

🛠️ Ready for production deployment"

git push -u origin main
```

---

## 🎨 إعداد Frontend (paft-system)

### 1️⃣ الانتقال لمجلد Frontend وإعداد Git
```bash
cd ../paft-system

# إزالة أي git موجود (إذا كان موجود)
rmdir /s /q .git

# إنشاء git جديد
git init
git branch -M main
```

### 2️⃣ إضافة المستودع البعيد
```bash
git remote add origin https://github.com/Tarqumi/PAFT_System.git
```

### 3️⃣ إضافة الملفات والرفع
```bash
git add .
git commit -m "Initial commit: PAFT Frontend System

✨ Next.js Frontend Features:
- Next.js 15 with App Router
- TypeScript 5 & Tailwind CSS 4
- React 19 with modern hooks
- Interactive maps with React Leaflet
- Responsive design for all devices
- Shopping cart functionality
- Admin dashboard with authentication

🏗️ Architecture:
- App Router with nested layouts
- Context providers for auth & cart
- Custom components with Lucide icons
- Static data management
- TypeScript interfaces

📱 Pages & Features:
- Homepage with video hero
- Product catalog with categories
- Company information & journey
- Interactive market coverage maps
- Contact forms & quote requests
- Admin dashboard for content management
- Authentication system

🎨 UI/UX:
- Modern responsive design
- Tailwind CSS 4 styling
- Custom color system
- Accessible components
- Mobile-first approach

🔗 API Integration:
- RESTful API communication
- JWT token management
- Error handling & loading states

🚀 Ready for production deployment"

git push -u origin main
```

---

## 📋 ملاحظات مهمة:

### 🔧 إعداد البيئة المحلية:

**Backend (.env):**
```env
PORT=3001
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=
DB_DATABASE=paft_cms
JWT_SECRET=paft-super-secret-key-change-me-in-production
JWT_EXPIRATION=1d
```

**Frontend (.env.local):**
```env
NEXT_PRIVATE_TURBO=false
FAST_REFRESH=false
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

### 🚀 تشغيل المشاريع:

**Backend:**
```bash
cd paft-system-backend
npm install
npm run start:dev
```

**Frontend:**
```bash
cd paft-system
npm install
npm run dev
```

### 🌐 الروابط:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001/api
- **Admin Dashboard**: http://localhost:3000/admin

### 🔐 بيانات الدخول:
- **Admin**: Abdelrahman@gmail.com / admin123
- **User**: mohamed@example.com / user123

---

## ✅ التحقق من الرفع:
1. تأكد من رفع Backend على: https://github.com/Tarqumi/Paft-System-backend
2. تأكد من رفع Frontend على: https://github.com/Tarqumi/PAFT_System
3. تحقق من وجود جميع الملفات في كل مستودع
4. تأكد من عدم رفع ملفات .env (محمية بـ .gitignore)

## 🎯 الخطوات التالية:
- إضافة README.md مفصل لكل مستودع ✅ (تم إنشاؤهما)
- إعداد GitHub Actions للـ CI/CD
- إضافة badges للمستودعات
- توثيق API endpoints

---

## 🚨 تنبيه مهم:
تأكد من أن المستودعين موجودين على GitHub قبل تشغيل أوامر git push. إذا لم يكونا موجودين، قم بإنشائهما أولاً على GitHub.com