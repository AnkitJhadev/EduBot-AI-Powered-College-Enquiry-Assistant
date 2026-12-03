# EduBot — College Enquiry Assistant

A college enquiry platform with a student web app, an admin panel and a Node.js API. Students sign up with their roll number and verify their phone with an SMS OTP. An admin then approves or rejects each registration before the student can log in.

> **Status:** Phase 1 (accounts, OTP verification, admin approval) is built. Phase 2, the AI enquiry chat, is not built yet. See the [Roadmap](#roadmap).

---

## What's built

**Student app** (`frontend/`)
- Registration with full name, email, roll number, mobile number and password
- Phone verification by SMS OTP
- Login, protected routes and a home dashboard

**Admin panel** (`admin-frontend/`)
- Admin registration and login
- Dashboard listing student registrations by status
- Approve or reject a pending student

**API** (`backend/`)
- Express 5 REST API with JWT auth and bcrypt password hashing
- PostgreSQL through Prisma (`Student`, `Admin` and a `StudentStatus` enum)
- OTP sent and verified through [Message Central](https://www.messagecentral.com/); the verification ID is kept in Upstash Redis with a 10-minute TTL
- Account lifecycle: `PENDING_ADMIN_APPROVAL` → `APPROVED` or `REJECTED`

## Architecture

```
┌──────────────────┐    ┌──────────────────┐
│  Student web app │    │   Admin panel    │
│  React 19 + CRA  │    │  React 19 + CRA  │
│  Tailwind CSS    │    │  Tailwind CSS    │
└────────┬─────────┘    └────────┬─────────┘
         │  /api/*               │  /api/admin/*
         └───────────┬───────────┘
              ┌──────▼──────┐        ┌──────────────────┐
              │ Express API │───────▶│ Message Central  │  SMS OTP
              │ JWT, bcrypt │        └──────────────────┘
              └──┬───────┬──┘
     ┌───────────▼─┐   ┌─▼────────────┐
     │ PostgreSQL  │   │ Upstash Redis│  OTP verification IDs (TTL 600s)
     │  (Prisma)   │   └──────────────┘
     └─────────────┘
```

## API

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| POST | `/api/register` | — | Create a student and send an OTP |
| POST | `/api/verify-otp` | — | Verify the phone OTP |
| POST | `/api/login` | — | Student login (only for approved accounts) |
| GET | `/api/me` | Student JWT | Current student |
| POST | `/api/admin/register` | — | Create an admin |
| POST | `/api/admin/login` | — | Admin login |
| GET | `/api/admin/students` | Admin JWT | List student registrations |
| PATCH | `/api/admin/students/:id/approve` | Admin JWT | Approve a student |
| PATCH | `/api/admin/students/:id/reject` | Admin JWT | Reject a student |
| GET | `/api/admin/me` | Admin JWT | Current admin |

## Tech stack

React 19 · React Router 7 · Tailwind CSS · Node.js · Express 5 · Prisma · PostgreSQL · Upstash Redis · JWT · bcrypt · Message Central

## Running locally

**Prerequisites:** Node.js 18+, a PostgreSQL database, an Upstash Redis database and a Message Central account.

```bash
# 1. API
cd backend
cp .env.example .env        # fill in the values
npm install
npx prisma migrate dev
npm run dev                 # http://localhost:5000

# 2. Student app
cd ../frontend
npm install
npm start

# 3. Admin panel
cd ../admin-frontend
npm install
npm start
```

### Environment variables (`backend/.env`)

| Variable | Description |
|---|---|
| `PORT` | API port (default 5000) |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret for signing JWTs |
| `JWT_EXPIRES_IN` | Token lifetime, e.g. `7d` |
| `UPSTASH_REDIS_REST_URL` | Upstash Redis REST URL |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis REST token |
| `MESSAGE_CENTRAL_CUSTOMER_ID` | Message Central customer ID |
| `MESSAGE_CENTRAL_AUTH_TOKEN` | Message Central auth token |

## Roadmap

- [ ] AI enquiry chat that answers questions about admissions, courses, fees and placements from a college-specific knowledge base (RAG)
- [ ] Admin upload for knowledge-base documents
- [ ] Rate limiting on the OTP and login endpoints
- [ ] API tests and a CI workflow
