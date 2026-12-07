# AucEstate

Real-time real-estate auction platform. A learning project inspired by an
existing auction website. Identity, payments and deed transfer are simulated.

> Status: in development (Phase 0: foundation and docs)

## Planned features
- Live bidding with real-time updates (Socket.io)
- Auction lifecycle: upcoming, live, ended, awarded
- Deposits, winner selection and deed-transfer flow (simulated)
- Partner onboarding and admin dashboard
- Arabic and English UI (RTL/LTR) with light and dark themes

## Tech stack
Node.js, Express, MongoDB, Socket.io, React, TypeScript, Tailwind, Docker

## Documentation
- [Business rules](docs/BUSINESS_RULES.md)

## Getting started

### Backend
    cd backend
    cp .env.example .env
    npm install
    npm run dev

### Frontend
    cd frontend
    npm install
    npm run dev
