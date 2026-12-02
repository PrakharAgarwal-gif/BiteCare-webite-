# BiteCare (HealthBot) — Multilingual Medical Information Assistant

A Smart India Hackathon (SIH) 2025 frontend web application providing accessible, multilingual health-query chat support in English, Hindi, Odia, and Bengali.

🌐 **Live Demo:** [bite-care-webite.vercel.app](https://bite-care-webite.vercel.app)

---

## Overview

**BiteCare (HealthBot)** is a responsive **Next.js** and **TypeScript** web interface built to help users ask general health and symptom questions in regional Indian languages and receive structured answers through an external health-query API.

> **Disclaimer:** This application provides general health awareness information only and is not a substitute for professional medical diagnosis or emergency care.

---

## Problem Statement

Language barriers often prevent users across India from easily understanding basic health and symptom guidance online. This project aims to make general health Q&A accessible through a clean chat experience supporting multiple Indian languages.

---

## Features

- **Multilingual Health Chat (`/chat`):** Interactive chat interface supporting English (`en`), Odia (`or`), Hindi (`hi`), and Bengali (`bn`).
- **Next.js API Proxy (`/api/health-query`):** Validates and sanitizes user questions (up to 1,000 characters), forwards queries with a 30-second timeout to the external health backend, and returns localized fallback guidance if the upstream service is unreachable.
- **Accessible UI Components:** Built with Tailwind CSS and Radix UI (`shadcn/ui`) primitives for desktop and mobile responsiveness.

*(Note: This repository contains the frontend web application and Next.js API route. Any separate backend services or hospital-finder modules are not included in this repository.)*

---

## Technology Stack

- **Framework:** Next.js (App Router), React, TypeScript
- **Styling & UI:** Tailwind CSS, Radix UI (`shadcn/ui`), Lucide Icons
- **External API Integration:** REST `POST` integration to `https://bite-care-api.vercel.app/health_query` via `lib/health-api.ts`

---

## Architecture

```text
Browser UI (/ and /chat)
   │  POST /api/health-query { question, language }
   ▼
Next.js API Route (app/api/health-query/route.ts)
   │  Input validation & timeout handling (30s)
   ▼
External Health API (https://bite-care-api.vercel.app/health_query)
   │  (Falls back to localized guidance message if unavailable)
```

---

## Project Structure

```text
BiteCare-webite-/
├── app/
│   ├── page.tsx                     # Landing page (SIH 2025 overview)
│   ├── chat/page.tsx                # Multilingual chat page
│   └── api/health-query/route.ts    # Backend proxy & error-fallback handler
├── components/
│   ├── header.tsx                   # Navigation bar
│   ├── chat-interface.tsx           # Interactive chat client component
│   └── ui/                          # Radix/shadcn reusable UI components
├── lib/health-api.ts                # Health API client & multilingual fallbacks
└── package.json
```

---

## Prerequisites

- **Node.js** v18+ and **npm**

---

## Installation

```bash
git clone https://github.com/PrakharAgarwal-gif/BiteCare-webite-.git
cd BiteCare-webite-
npm install
```

---

## Configuration

No custom `.env` file is required to run the frontend locally; the API route forwards requests to the configured health API endpoint in `lib/health-api.ts`.

---

## Running the Project

```powershell
npm run dev
```

Open **`http://localhost:3000`** in your browser and click **Start Health Chat** (or visit `http://localhost:3000/chat`).

To create a production build:
```powershell
npm run build
npm start
```

---

## My Contribution

Contributed to team coordination, frontend integration, and connecting the Next.js chat workflow with the health-query API route and fallback handling.

---

## Screenshots

*(Screenshots of the landing page and multilingual chat view can be added under `public/screenshots/`.)*

---

## Testing

```powershell
npm run lint
npm run build
```

---

## Future Improvements

- Move the external health API URL into an environment variable (`HEALTH_API_URL`) instead of hardcoding it in `lib/health-api.ts`
- Remove duplicate lockfile (`pnpm-lock.yaml` or `package-lock.json`) so one package manager is standardized
- Add automated frontend component and API route tests
- Expand into additional healthcare workflows such as verified nearby hospital/clinic discovery

---

## Author

**Prakhar Agarwal**  
B.Tech Computer Science Engineering (DevOps Specialisation) — Bennett University

---

## Connect

- **GitHub:** [github.com/PrakharAgarwal-gif](https://github.com/PrakharAgarwal-gif)
- **LinkedIn:** [linkedin.com/in/prakhar-agarwal-86b130203](https://www.linkedin.com/in/prakhar-agarwal-86b130203/)
