# Hospital Appointment API

Node.js + TypeScript + Prisma CRUD module for patients, doctors, and appointments.

## Setup

1. Create a PostgreSQL database named `hospital_api`.
2. Run the SQL in `prisma/setup.sql`.
3. Copy `.env.example` to `.env` and set `DATABASE_URL`.
4. Install dependencies with `npm install`.
5. Run `npx prisma db pull`, clean `prisma/schema.prisma` as committed here, then run `npx prisma generate`.
6. Seed with `npm run seed`.
7. Verify with `npm test`.

## CRUD coverage

- Patient create, read, search, phone update, delete
- Doctor create, read, specialty search, delete
- Appointment booking with `connect` and nested `include`
- Full appointment fetch and upcoming doctor schedule
- Appointment status updates, bulk patient cancellation, and deletion

## Important

`.env` is ignored and must never be committed. The repository contains no database credentials.
