# MobiUz Welcome

**MobiUz Welcome** is a digital onboarding and welcome platform designed to provide a structured welcome experience and support users through a centralized web interface, administration panel, API services, and Telegram bot integration.

> This repository contains the project source code. Configuration values and service credentials must be provided through environment variables and kept out of version control.

## Project Structure

```
welcome-mobiuz/
├── bot/          # Telegram bot (Telegraf + TypeScript)
├── frontend/     # Main web frontend (React + TypeScript + Vite)
├── mobiuz-admin/# Admin dashboard (React + TypeScript + Vite)
└── mobiuz-api/  # API service (Node.js + Express + TypeScript)
```

## Technology Stack

| Component | Technologies |
|---|---|
| Main frontend | React, TypeScript, Vite, Tailwind CSS |
| Admin dashboard | React, TypeScript, Vite, TanStack Query |
| API | Node.js, Express, TypeScript |
| Bot | Node.js, Telegraf, TypeScript |
| Data & integrations | Supabase, MongoDB/Mongoose |
| UI / motion | Framer Motion, GSAP, Chart.js |
| Frontend state & routing | Zustand, React Router |
| Localization | i18next, react-i18next |

## Applications

### Frontend
The primary web interface. Built with React and TypeScript, with routing, localization, animation, and API integration libraries.

### Admin Dashboard
A separate administrative interface for managing and monitoring platform content and data.

### API Service
An Express-based service with authentication-related dependencies, request security middleware, rate limiting, and database integration.

### Telegram Bot
A Telegram integration built with Telegraf and TypeScript.

## Getting Started

Each application has its own dependencies and scripts. Install and run them from their respective directories.

### Frontend
```bash
cd frontend
npm install
npm run dev
``

Build:
```bash
npm run build
``

### Admin Dashboard
```bash
cd mobiuz-admin
npm install
npm run dev
``

### API
```bash
cd mobiuz-api
npm install
npm run dev
``

### Telegram Bot
```bash
cd bot
npm install
npm run dev
``

> Before running services, configure the required environment variables for your local setup. Never commit real tokens, passwords, private keys, or production secrets.

## Development Notes

- Keep each service's configuration separate.
- Use environment variables for secrets and deployment-specific settings.
- Review the deployment configuration before publishing or deploying.
- Run build/lint checks for the relevant application before merging changes.

## License

No license has been declared for this repository yet. Unless a license is added, the code is not automatically granted permission for reuse, redistribution, or modification.
