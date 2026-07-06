# AKMAL Quranic Reporting System (AQRIS)
TOKEN: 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
AQRIS is a web-based system designed to digitize **daily Quranic learning reporting, monitoring, and analytics** for AKMAL Headquarters (HQ), branches (cawangan), teachers (guru), students, and parents.

The system replaces manual reporting (books, WhatsApp) with a **structured, role-based platform** supporting **Tahsin**, **Hafazan 30 Juz**, and **Syahadah Al-Quran** programs.

---

## 📌 Key Features

- ✅ Daily Quranic learning reports (Tahsin, Hafazan, Syahadah)
- ✅ Attendance tracking
- ✅ Approval workflow (Guru → Mudir → Parent)
- ✅ Ranking system (Hafazan & Syahadah)
- ✅ On-track / Off-track performance monitoring
- ✅ Multi-branch (HQ & Cawangan) support
- ✅ Role-based access control (RBAC)
- ✅ Analytics dashboards
- ✅ Optional WhatsApp & notification integration
- ✅ Export reports (PDF / Excel – backend-ready)

---

## 🏗️ Project Structure

```
AQRIS/
├── web-content/        # Frontend (Vue 3 + Vite)
│   ├── src/
│   ├── public/
│   ├── index.html
│   ├── vite.config.ts
│   └── package.json
│
├── web-api/            # Backend API (Express + TypeORM)
│   ├── src/
│   │   ├── modules/
│   │   ├── entities/
│   │   ├── routes/
│   │   ├── middlewares/
│   │   └── index.ts
│   ├── ormconfig.ts
│   └── package.json
│
└── README.md
```

---

## 🧱 Technology Stack

### Frontend (web-content)
- Vue 3
- Vite
- TypeScript
- Pinia
- Vue Router
- Tailwind CSS
- ApexCharts
- FullCalendar
- Headless UI & Heroicons
- Axios

### Backend (web-api)
- Node.js (>= 20.19)
- Express.js 5
- TypeScript
- TypeORM
- MariaDB / MySQL
- JWT Authentication
- bcryptjs
- Swagger
- Jest

---

## 🚀 Getting Started

### Prerequisites
- Node.js >= 20.19.0
- npm >= 9
- MariaDB / MySQL

---

## ▶️ Frontend Setup

```bash
cd web-content
npm install
npm run dev
```

Frontend URL:
```
http://localhost:5173
```

---

## ▶️ Backend Setup

Create `.env` file inside `web-api`:

```env
NODE_ENV=development
PORT=3000

DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_password
DB_NAME=aqaris_db

JWT_SECRET=super_secret_key
```

Run backend:

```bash
cd web-api
npm install
npm run dev
```

Backend URL:
```
http://localhost:3000
```

Swagger Docs:
```
http://localhost:3000/api-docs
```

---

## 🔄 Workflow Overview

1. Guru submits daily report
2. Mudir reviews and approves
3. Parent views approved report

Blacklisted students will have reports **held** from parent view.

---

## 🔐 Security

- JWT authentication
- Role-based access control (RBAC)
- Rate limiting
- Input validation

---

## 📄 License

MIT License

---

## 👤 Author

zulkifli3848@gmail.com  
AKMAL Quranic Education System
