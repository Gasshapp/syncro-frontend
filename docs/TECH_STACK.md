# Syncro Frontend — Tech Stack

## 1. Core Framework

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | Next.js 16 (App Router) | Server components, file-based routing, SSR/SSG |
| **Language** | TypeScript (strict) | Type safety across the entire frontend |
| **React** | React 19 | UI rendering with Server Components support |
| **Bundler** | Turbopack (via Next.js) | Fast dev builds, HMR |

---

## 2. Styling

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **CSS Framework** | Tailwind CSS 4 | Utility-first styling |
| **PostCSS** | @tailwindcss/postcss | Tailwind v4 integration |
| **Class Utilities** | clsx + tailwind-merge | Conditional and conflict-free class merging |
| **Icons** | Lucide React | Consistent, tree-shakeable icon library |

---

## 3. State Management

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Client State** | Zustand | Lightweight stores for UI state (active tag, sidebar, modals) |
| **Server State** | TanStack React Query | API data fetching, caching, invalidation, optimistic updates |
| **URL State** | Next.js searchParams | Filter state (date range, tag filter) in the URL for shareability |

---

## 4. Authentication

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Auth Provider** | Clerk (@clerk/nextjs) | Sign-in, sign-up, session management, MFA, social logins |
| **Middleware** | Clerk middleware | Route protection (public vs authenticated routes) |
| **Billing UI** | Clerk Billing portal | Embedded subscription management |

---

## 5. Real-Time

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **WebSocket Client** | socket.io-client | Real-time presence, notifications, live event updates |

---

## 6. Utilities

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Validation** | Zod | Runtime validation of API responses and form inputs |
| **Date Handling** | date-fns | Lightweight date formatting, comparison, manipulation |

---

## 7. Development

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Linting** | ESLint + eslint-config-next | Code quality, Next.js-specific rules |
| **Formatting** | Prettier | Consistent code style |
| **Type Checking** | TypeScript (tsc --noEmit) | Compile-time type verification |

---

## 8. Deployment

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Containerization** | Docker (multi-stage) | Production image with standalone output |
| **Hosting** | OVH Managed Kubernetes (MKS) | Same cluster as the backend |
| **CDN/Static** | Next.js static optimization | Automatic static page generation where possible |

---

## 9. Dependencies Summary

### Production
- `next` — Framework
- `react` / `react-dom` — UI
- `@clerk/nextjs` — Authentication
- `@tanstack/react-query` — Server state
- `zustand` — Client state
- `socket.io-client` — WebSocket
- `tailwindcss` / `@tailwindcss/postcss` / `postcss` — Styling
- `clsx` / `tailwind-merge` — Class utilities
- `lucide-react` — Icons
- `zod` — Validation
- `date-fns` — Dates

### Development
- `typescript` — Type system
- `@types/react` / `@types/react-dom` / `@types/node` — Type definitions
- `eslint` / `eslint-config-next` — Linting
- `@typescript-eslint/parser` / `@typescript-eslint/eslint-plugin` — TS linting
- `prettier` — Formatting
