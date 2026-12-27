# FinTrack Frontend

**FinTrack** is a personal finance tracker built with Next.js. It lets you record income and expenses, attach receipts, filter and search transactions, view spending charts, export records to Excel, and protect your account with two-factor authentication (2FA) and device biometric unlock.

> This repository is the **frontend (web app)** only. It talks to the FinTrack backend API (default local URL: `http://127.0.0.1:5000`).

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [How Key Features Work](#how-key-features-work)
- [Backend API Endpoints Used](#backend-api-endpoints-used)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [More Documentation](#more-documentation)

---

## Features

- **Dashboard (`/`)**: Shows your net balance, total credit, total debit, transaction counts, and your 5 most recent transactions.
- **Transactions (`/transactions`)**:
  - Add, edit, and delete transactions (income as `credit`, expenses as `debit`).
  - Switch between **Card view** (12 per page) and **Table view** (10 per page).
  - **Search** by description or category (automatically trimmed and debounced).
  - **Filter by type**: `All`, `Credit`, or `Debit`.
  - **Filter by date range**: Filters on the actual transaction date in **IST (`Asia/Kolkata`)**.
  - **Live summary bar** showing total credit, total debit, and net balance for the currently filtered results.
  - **Export to Excel (`.xlsx`)**: Downloads the currently filtered transactions as a formatted spreadsheet.
  - **Receipt attachments**: Upload and preview images or PDFs (up to 5 MB each).
  - **Transaction details modal**: View full description, category, location/coordinates (when present), transaction ID, created/updated timestamps, and receipt.
- **Analytics (`/analytics`)**: Monthly income vs. expense bar chart and spending breakdown by category.
- **Profile (`/profile`)**:
  - Update your name, phone, and profile photo.
  - Toggle **Privacy Mode** to mask monetary amounts (`******`).
  - Turn **Two-Factor Authentication (TOTP)** on or off.
  - Turn **Biometric Unlock** (Touch ID / Windows Hello / Android biometrics) on or off.
  - Shows the current **App Version** (read directly from `package.json`).
- **Authentication (`/auth/*`)**:
  - Register, sign in, and log out.
  - Automatic access-token refresh when a session expires.
  - Forgot password and reset password flows.
  - Optional 2FA verification step during login.
- **Smart Rate-Limit Handling**: Detects `429` responses, avoids spamming requests during a cooldown window, and shows a countdown notice (`RateLimitNotice`).
- **PWA Support**: Configured with `next-pwa` so the app can be installed on desktop and mobile devices.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| **Next.js 16** (Pages Router) | React framework and routing |
| **React 19** + **TypeScript** | UI library and type safety |
| **Redux Toolkit** + **React Redux** | State management (auth, transactions, privacy, biometrics) |
| **Tailwind CSS v4** | Styling |
| **Framer Motion** | Animations and transitions |
| **Zod** | Runtime form and schema validation |
| **Lucide React** | Icons |
| **React Dropzone** | Drag-and-drop receipt uploads |
| **React Toastify** | Toast notifications |
| **SheetJS (`xlsx`)** | Export transactions to `.xlsx` |
| **`next-pwa`** | Progressive Web App / service worker support |

---

## Quick Start

### 1. Prerequisites

- **Node.js 20+** (recommended) and **npm**
- A running **FinTrack backend API** (locally or hosted)

### 2. Install dependencies

```bash
npm install
```

> **Note:** If `npm ci` complains about `package-lock.json` being out of sync for `@emnapi/*` packages on your OS, use `npm install` (or `npm install --no-package-lock` to avoid changing the lockfile).

### 3. Configure environment variables

Create a `.env.local` file (or `.env`) in the project root:

```env
NEXT_PUBLIC_APP_ENV=local
NEXT_PUBLIC_API_URL_LOCAL=http://127.0.0.1:5000
NEXT_PUBLIC_API_URL=http://127.0.0.1:5000
```

See [Environment Variables](#environment-variables) below for production and optional settings.

### 4. Run the development server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `NEXT_PUBLIC_APP_ENV` | No | `local` | Set to `prod` in production so `lib/api.ts` uses `NEXT_PUBLIC_API_URL_PROD`; otherwise it uses `NEXT_PUBLIC_API_URL_LOCAL`. |
| `NEXT_PUBLIC_API_URL_LOCAL` | No | `http://127.0.0.1:5000` | Backend API base URL when `NEXT_PUBLIC_APP_ENV` is not `prod`. |
| `NEXT_PUBLIC_API_URL_PROD` | In production | `""` | Backend API base URL when `NEXT_PUBLIC_APP_ENV=prod`. |
| `NEXT_PUBLIC_API_URL` | No | `http://127.0.0.1:5000` | Used by Next.js `/api/:path*` rewrites in `next.config.ts`. |
| `NEXT_PUBLIC_LOCATIONIQ_KEY` | No | — | Optional LocationIQ API key used by the reverse-geocoding helper in `TransactionModal.tsx` (geolocation lookup is currently disabled). |

> **Tip:** Never commit `.env` or `.env.local` files containing real keys or secrets.

---

## Available Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the Next.js development server on port `3000`. |
| `npm run build` | Builds the app for production. |
| `npm run start` | Starts the production Next.js server (run `npm run build` first). |
| `npm run lint` | Runs ESLint across the project. |

---

## Project Structure

```text
Fintrack-frontend/
├── components/
│   ├── BiometricGate.tsx          # Lock screen for biometric unlock
│   ├── ConfirmDialog.tsx          # Reusable delete/confirm popup
│   ├── DateRangePicker.tsx        # From/To date filter inputs
│   ├── Layout.tsx                 # Shared page shell (Navbar + Sidebar)
│   ├── Navbar.tsx                 # Top navigation bar
│   ├── RateLimitNotice.tsx        # Cooldown banner for HTTP 429 responses
│   ├── ReceiptViewer.tsx          # Image/PDF receipt preview modal
│   ├── Sidebar.tsx                # Mobile/tablet navigation drawer
│   ├── SummaryCard.tsx            # Dashboard stat card
│   ├── TransactionCard.tsx        # Single transaction card (card view)
│   ├── TransactionDetailModal.tsx # Full transaction details popup
│   ├── TransactionModal.tsx       # Add / Edit transaction form modal
│   ├── TransactionTable.tsx       # Paginated, sortable table (table view)
│   └── TotpSetupModal.tsx         # QR code + backup codes modal for 2FA
├── lib/
│   ├── api.ts                     # Fetch wrapper, auth refresh, error & 429 handling
│   ├── biometric.ts               # WebAuthn helper and localStorage state
│   ├── dateUtils.ts               # IST date/time formatters and YYYY-MM-DD key helper
│   ├── exportXlsx.ts              # Excel (.xlsx) export utility
│   └── rateLimit.ts               # Endpoint policy mapping and cooldown tracking
├── pages/
│   ├── auth/
│   │   ├── login.tsx              # Sign in + register + 2FA verification step
│   │   ├── forgot-password.tsx    # Request password reset email
│   │   └── reset-password.tsx     # Complete password reset
│   ├── _app.tsx                   # Redux provider, session restore, BiometricGate, toasts
│   ├── _document.tsx              # Custom HTML document
│   ├── index.tsx                  # Dashboard
│   ├── transactions.tsx           # Transactions list, filters, search, export
│   ├── analytics.tsx              # Monthly and category charts
│   └── profile.tsx                # Profile, privacy mode, 2FA, biometric, app version
├── store/
│   ├── index.ts                   # Redux store setup & pre-hydration
│   ├── authSlice.ts               # Login, register, MFA, logout, profile updates
│   ├── transactionSlice.ts        # CRUD + fetch all transactions & summary
│   ├── privacySlice.ts            # Hide/show monetary amounts
│   └── biometricSlice.ts          # Biometric enabled/locked/supported state
├── styles/
│   └── globals.css                # Tailwind v4 theme tokens and global styles
├── types/
│   └── index.ts                   # Zod schemas and TypeScript types
├── utils/
│   └── toast.ts                   # Toast notification helpers
├── public/                        # Static assets, icons, PWA manifest
├── BIOMETRIC.md                   # Deep dive into WebAuthn biometric lock
├── TOTP.md                        # Deep dive into 2FA (TOTP)
├── next.config.ts                 # Next.js, PWA, and API rewrite config
├── vercel.json                    # Vercel build settings and security headers
├── Dockerfile                     # Multi-stage Docker build
└── package.json                   # Dependencies, scripts, and app version
```

---

## How Key Features Work

### Transactions & Filtering
- When you open the Dashboard or Transactions page, the app loads your transactions from `/api/transactions?page=1&per_page=10000` into Redux and filters them **on the client side** so switching views and filters feels instant.
- **Categories** supported: `Food & Dining`, `Transport`, `Shopping`, `Entertainment`, `Healthcare`, `Housing`, `Salary`, `Investment`, `Transfer`, and `Other`.
- **Date range filtering** converts each transaction's `date` field (not `createdAt`) into an **IST (`Asia/Kolkata`)** `YYYY-MM-DD` key using `toISTDateKey()` in `lib/dateUtils.ts`. This avoids off-by-one-day bugs between `12:00 AM` and `5:29 AM` IST and makes sure missing/invalid dates don't slip through an active date filter.
- **Export XLSX** always exports the **filtered** list currently shown, so you can filter by month or type and download just those rows.
- All currency values are formatted in **INR (`₹`)** using the `en-IN` locale.

### Authentication & Session Refresh
- Access and refresh tokens are stored in `localStorage` as `ft_token` and `ft_refresh_token`.
- If a request returns `401 Unauthorized`, `lib/api.ts` automatically calls `/api/auth/refresh` and retries the original request once.
- If refresh fails (and was not simply rate-limited with `429`), tokens are cleared and you are redirected to `/auth/login`.

### Security: 2FA vs. Biometric Unlock
- **Two-Factor Authentication (TOTP)** is real server-side authentication using an authenticator app (Google Authenticator, Authy, 1Password, etc.) and backup codes. See [`TOTP.md`](./TOTP.md) for full details.
- **Biometric Unlock** is a client-side UI lock using your device's WebAuthn platform authenticator (Windows Hello, Touch ID, Android biometrics). See [`BIOMETRIC.md`](./BIOMETRIC.md) for full details.

### App Version & PWA Caching
- The footer on the **Profile** page displays `App Version <version>` directly from `package.json`.
- Because `next-pwa` is enabled in production builds (`next.config.ts`), browsers may keep showing an older cached build after a new deploy until the service worker updates or is cleared.

---

## Backend API Endpoints Used

| Group | Method | Endpoint | Purpose |
|---|---|---|---|
| Auth | `POST` | `/api/auth/register` | Create a new account |
| Auth | `POST` | `/api/auth/login` | Sign in (returns tokens or an MFA challenge) |
| Auth | `POST` | `/api/auth/login/verify` | Verify TOTP / backup code during login |
| Auth | `POST` | `/api/auth/refresh` | Refresh an expired access token |
| Auth | `GET` / `PATCH` | `/api/auth/me` | Fetch or update the logged-in user's profile |
| Auth | `POST` | `/api/auth/forgot-password` | Start password reset |
| Auth | `POST` | `/api/auth/reset-password` | Finish password reset |
| 2FA | `POST` | `/api/auth/totp/setup` | Generate TOTP secret and QR code |
| 2FA | `POST` | `/api/auth/totp/activate` | Confirm code and enable 2FA (returns backup codes) |
| 2FA | `POST` | `/api/auth/totp/disable` | Disable 2FA (requires password) |
| Transactions | `GET` | `/api/transactions?page=1&per_page=10000` | Fetch all transactions |
| Transactions | `GET` | `/api/transactions/summary` | Fetch totals, monthly series, and category breakdown for Analytics |
| Transactions | `POST` | `/api/transactions` | Create a transaction |
| Transactions | `PATCH` | `/api/transactions/:id` | Update a transaction |
| Transactions | `DELETE` | `/api/transactions/:id` | Delete a transaction |

---

## Deployment

### Vercel
This repo includes `vercel.json` configured for Next.js (`npm install`, `npm run build`) with security headers and cache rules for `/sw.js` and `/icons/*`.

Set these environment variables in your Vercel project settings:

```env
NEXT_PUBLIC_APP_ENV=prod
NEXT_PUBLIC_API_URL_PROD=https://your-backend-url.com
NEXT_PUBLIC_API_URL=https://your-backend-url.com
```

### Docker
A multi-stage `Dockerfile` is included:

```bash
docker build -t fintrack-frontend .
docker run -p 3000:3000 fintrack-frontend
```

> **Note:** The `Dockerfile` copies `.next/standalone`, which requires adding `output: 'standalone'` to `next.config.ts` before building the Docker image.

---

## Troubleshooting

- **Still seeing an old App Version after deploying?**
  1. Confirm your host (e.g. Vercel) is connected to this repository and the `main` branch, and check that the latest build succeeded.
  2. Hard-refresh the page, or open DevTools → **Application → Service Workers → Unregister** and clear site data to drop the cached PWA bundle.
- **API calls failing locally (network error / CORS)?**
  Make sure the backend is running at `http://127.0.0.1:5000`, or update `NEXT_PUBLIC_API_URL_LOCAL` and `NEXT_PUBLIC_API_URL` in `.env.local`, then restart `npm run dev`.
- **Seeing a "Too many requests" countdown?**
  That comes from the backend's rate limiter (`HTTP 429`). Wait for the countdown to finish; the frontend intentionally skips sending repeat requests during the cooldown.
- **Date filter seems empty or off by a day?**
  Make sure your transaction has a valid `date` field. Filtering matches the transaction date in **IST (`Asia/Kolkata`)**.
- **`npm ci` fails with missing `@emnapi/*` errors?**
  Use `npm install` instead (the lockfile may have been generated on a different platform).

---

## More Documentation

- [`BIOMETRIC.md`](./BIOMETRIC.md) — How WebAuthn biometric unlock works and its security model.
- [`TOTP.md`](./TOTP.md) — How authenticator-app 2FA works across backend and frontend.
