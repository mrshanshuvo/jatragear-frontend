# GearUp (JatraGear) — Frontend

Next.js 16 (App Router) + React 19 + TypeScript frontend for the **GearUp** sports and outdoor equipment rental platform, providing public gear browsing, authentication, and role-based dashboards for Customers, Providers, and Admins.

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Application Routes](#application-routes)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Deployment](#deployment)

## Key Features

- **Public Catalog & Booking**: Landing page (`HeroSection`, `HowItWorksSection`, `FeaturedGearSection`, `ProviderCtaSection`, `TestimonialsSection`, `FaqSection`), gear catalog (`/gear`), gear detail and booking (`/gear/[id]`), plus `/contact`, `/privacy`, and `/terms`.
- **Authentication & Edge Route Guard (`src/proxy.ts`, `src/stores/authStore.ts`)**: Persisted Zustand auth store (`gearup-auth`) with cookie-synced JWT (`accessToken`), automatic silent refresh on `401` (`POST /auth/refresh-token`), and role-based route protection for `/dashboard/admin`, `/dashboard/provider`, and `/dashboard/customer`.
- **Customer Dashboard**: Order tracking (`/dashboard/customer/orders`), order details with `StripePaymentModal.tsx`, review submission (`ReviewModal.tsx`), and profile management.
- **Provider Dashboard**: Gear inventory list, create new gear (`/dashboard/provider/gear/new`), edit gear (`/dashboard/provider/gear/[id]/edit`), incoming rental orders, and profile management.
- **Admin Dashboard**: Manage categories, gear catalog, rentals, users, and profile.

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Framework** | Next.js 16 (`next@16.2.12`, App Router), React 19, TypeScript 5 |
| **Styling & UI** | Tailwind CSS 4, `shadcn`, `@base-ui/react`, Lucide React, `next-themes`, Sonner |
| **State & Data** | Zustand 5 (`persist`), TanStack React Query 5, Axios, `js-cookie`, React Hook Form + Zod 4 |
| **Payments** | Stripe (`@stripe/react-stripe-js`, `@stripe/stripe-js`) |
| **Code Quality** | ESLint, Prettier (`prettier-plugin-tailwindcss`), Husky, `lint-staged` |
| **Deployment** | Vercel (`vercel.json`, `framework: "nextjs"`) |

## Application Routes

- **Public (`src/app/(public)/`)**: `/`, `/gear`, `/gear/[id]`, `/contact`, `/privacy`, `/terms`
- **Auth & Payment**: `/auth/login`, `/auth/register`, `/payment/success`, `/payment/cancel`
- **Dashboard (`src/app/dashboard/`)**:
  - Customer: `/dashboard/customer`, `/dashboard/customer/orders`, `/dashboard/customer/orders/[id]`, `/dashboard/customer/profile`
  - Provider: `/dashboard/provider`, `/dashboard/provider/gear`, `/dashboard/provider/gear/new`, `/dashboard/provider/gear/[id]/edit`, `/dashboard/provider/orders`, `/dashboard/provider/profile`
  - Admin: `/dashboard/admin`, `/dashboard/admin/categories`, `/dashboard/admin/gear`, `/dashboard/admin/rentals`, `/dashboard/admin/users`, `/dashboard/admin/profile`

## Architecture

`src/app/layout.tsx` wraps the application in `AppProviders` (`QueryClientProvider`, `ThemeProvider`, `Toaster`). Domain API calls are organized into `src/services/*.service.ts` and React Query hooks (`src/hooks/use*.ts`) backed by `axiosInstance` (`src/lib/axios.ts`).

## Prerequisites

- **Node.js** `20+`
- Running instance of [`jatragear-backend`](https://github.com/mrshanshuvo/jatragear-backend)

## Installation & Setup

```bash
git clone https://github.com/mrshanshuvo/jatragear-frontend.git
cd jatragear-frontend
npm install
```

Create `.env.local` with the backend API URL:

```ini
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

Start the development server:

```bash
npm run dev
```

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | Yes | Base URL of the GearUp backend API (`src/lib/axios.ts`) |

## Available Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `next dev` | Start Next.js development server |
| `build` | `next build` | Build production bundle |
| `start` | `next start` | Start production server |
| `lint` | `eslint .` | Run ESLint |
| `format` | `prettier --write .` | Format files with Prettier |
| `format:check` | `prettier --check .` | Check Prettier formatting |

## Deployment

Configured for Vercel (`vercel.json`) with GitHub Actions CI (`.github/workflows/ci.yml`).
