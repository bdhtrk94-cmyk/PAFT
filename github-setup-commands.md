# 🚀 رفع مشروع PAFT على GitHub

## الخطوات المطلوبة:

### 1️⃣ إنشاء مستودع جديد على GitHub
1. اذهب إلى [GitHub.com](https://github.com)
2. اضغط على "New repository" أو "+"
3. اسم المستودع: `paft-plastic-pallets-system`
4. اختر Private أو Public حسب رغبتك
5. **لا تضيف** README أو .gitignore (موجودان بالفعل)
6. اضغط "Create repository"

### 2️⃣ تحديث رابط المستودع البعيد
```bash
# استبدل YOUR_USERNAME باسم المستخدم الخاص بك على GitHub
git remote set-url origin https://github.com/YOUR_USERNAME/paft-plastic-pallets-system.git
```

### 3️⃣ إضافة جميع الملفات والرفع
```bash
# إضافة جميع الملفات
git add .

# إنشاء commit شامل
git commit -m "Complete PAFT Plastic Pallets System

✨ Features:
- Next.js 15 frontend with TypeScript & Tailwind CSS
- NestJS 11 backend with MySQL & TypeORM
- JWT authentication with role-based access
- Admin dashboard for product & content management
- Interactive maps with Leaflet
- Shopping cart & order management
- Responsive design for all devices
- Complete database seeding system

🏗️ Architecture:
- Frontend: Next.js App Router, React 19, TypeScript 5
- Backend: NestJS, MySQL, Passport.js, Winston logging
- Database: MySQL with TypeORM entities
- Security: Helmet, bcrypt, rate limiting

🚀 Ready for production deployment"

# رفع المشروع إلى GitHub
git push -u origin main
```

### 4️⃣ التحقق من الرفع
بعد تشغيل الأوامر، اذهب إلى رابط المستودع على GitHub للتأكد من رفع جميع الملفات.

---

## 📋 معلومات المشروع:

### 🏢 عن PAFT:
- شركة رائدة في تصنيع الطبليات البلاستيكية في مصر
- تأسست عام 2010، أكثر من 50 موظف
- شهادات: ISO 9001, ISO 14001, HACCP
- الأسواق المستهدفة: الصناعات الدوائية، الغذائية، التصدير

### 💻 التقنيات المستخدمة:
**Frontend (paft-system):**
- Next.js 15 with App Router
- TypeScript 5 & Tailwind CSS 4
- React Leaflet للخرائط التفاعلية
- Lucide React للأيقونات

**Backend (paft-system-backend):**
- NestJS 11 with TypeScript 5
- MySQL with TypeORM
- JWT Authentication with Passport.js
- Winston للسجلات

### 🔧 إعداد البيئة المحلية:
```bash
# Backend
cd paft-system-backend
npm install
cp .env.example .env
# قم بتعديل .env بمعلومات قاعدة البيانات
npm run start:dev

# Frontend (في terminal آخر)
cd paft-system
npm install
cp .env.example .env.local
npm run dev
```

### 🌐 الروابط:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001/api
- **Admin Dashboard**: http://localhost:3000/admin

### 🔐 بيانات الدخول الافتراضية:
- **Admin**: Abdelrahman@gmail.com / admin123
- **User**: mohamed@example.com / user123

### 📊 قاعدة البيانات:
- **اسم قاعدة البيانات**: `paft_cms`
- **الجداول**: users, products, orders, pages, site_content, order_items
- **البيانات الأولية**: 2 مستخدمين، 6 منتجات، 3 صفحات، 3 محتويات موقع

---

## 🎯 الخطوات التالية بعد الرفع:
1. ✅ تأكد من رفع جميع الملفات على GitHub
2. 📝 أضف collaborators إذا كنت تعمل مع فريق
3. 🔒 تأكد من حماية branch main
4. 🚀 فكر في إعداد CI/CD للنشر التلقائي
5. 📖 أضف documentation إضافية إذا لزم الأمر