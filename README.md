# HealthCare Pro — Smart Health Management System

A full-stack MERN hospital management system with 5 role-based dashboards:
**Admin, Doctor, Nurse, Staff/Receptionist, and Patient.**

## Tech Stack
- **Backend:** Node.js, Express, MongoDB (Mongoose), JWT auth, bcrypt
- **Frontend:** React (Vite), React Router, Tailwind CSS, Recharts, Axios, react-hot-toast

## Prerequisites
- Node.js v18+ and npm
- MongoDB running locally (`mongodb://127.0.0.1:27017`) OR a free MongoDB Atlas cluster

## 1. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
```

Open `.env` and set your `MONGO_URI` (local Mongo works out of the box) and change
`JWT_SECRET` / `JWT_RESET_SECRET` to any long random strings.

Seed a default admin account + hospital departments:

```bash
npm run seed
```

This creates:
- Admin login: **admin@healthcarepro.com / Admin@123**
- Departments: General, Cardiology, Orthopedics, Neurology, Pediatrics, ENT, Dermatology

Start the API server:

```bash
npm run dev
```

The API runs at `http://localhost:5000`.

## 2. Frontend Setup

Open a second terminal:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

The app runs at `http://localhost:5173`.

## 3. Using the App

1. Log in as admin (`admin@healthcarepro.com` / `Admin@123`).
2. Go to **Manage Users** and create Doctor / Nurse / Staff accounts.
3. Go to **Departments** to add/edit departments (7 are seeded by default).
4. Log in as Staff to **register patients** and **book appointments**.
5. Log in as Doctor to see today's appointments and **add diagnosis/prescriptions**.
6. Log in as Nurse to **log vitals** and view the ward board.
7. New patients can also **self-register** from the login screen (`Create an account`).

## Project Structure

```
healthcare-pro/
├── backend/
│   ├── config/          # MongoDB connection
│   ├── models/          # Mongoose schemas (User, Patient, Appointment, ...)
│   ├── middleware/       # JWT auth, role-based access, error handling
│   ├── controllers/      # Route handlers / business logic
│   ├── routes/           # Express routers
│   ├── utils/             # Helpers (token generation, seed script)
│   └── server.js
└── frontend/
    └── src/
        ├── api/           # Axios instance with JWT interceptor
        ├── context/       # AuthContext
        ├── components/    # Sidebar, Topbar, Modal, StatCard, etc.
        └── pages/
            ├── auth/       # Login, Register, Forgot/Reset Password
            ├── common/     # Profile, Notifications (shared across roles)
            ├── admin/
            ├── doctor/
            ├── nurse/
            ├── staff/
            └── patient/
```

## Notes
- Profile photos and uploaded reports are stored as base64 strings directly on the
  document (no cloud storage wired up) — fine for a project/demo, but swap in
  S3/Cloudinary for production use.
- "Forgot Password" returns the reset token directly in the API response (no email
  service is configured) so you can test the full flow without SMTP setup.
- Revenue on the admin dashboard is a simple estimate (completed appointments ×
  flat consultation fee + medicine inventory value) — adjust the logic in
  `dashboardController.js` to match real billing data if you add one.
