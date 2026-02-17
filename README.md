# Syncro Frontend

Next.js frontend for the Syncro Consent-Based Availability Engine.

## What is this?

The user-facing application for Syncro. It provides a calendar interface with privacy-first scheduling, tag-based identity layers, real-time presence, and consent-based availability sharing.

**Key pages:**
- **Calendar** — Day/Week/Month views with Visual Gravity (importance-based styling), buffer zones, and Focus List
- **Contacts** — Manage contacts and per-tag trust level permissions with a live privacy preview
- **Requests** — Inbox/outbox for scheduling requests with urgency protocol support
- **Settings** — Profile, tag management, active hours editor, privacy simulator (Incognito Preview)
- **Billing** — Plan overview, usage stats, Clerk Billing portal
- **Guest Invite** — Public page for non-users to RSVP to specific events

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router, Turbopack) |
| Language | TypeScript (strict) |
| UI | React 19, Tailwind CSS 4, Lucide icons |
| Auth | Clerk (@clerk/nextjs) |
| Server State | TanStack React Query |
| Client State | Zustand |
| Real-Time | socket.io-client |
| Validation | Zod |
| Dates | date-fns |

## Project Structure

```
src/
├── app/
│   ├── (auth)/sign-in/        # Clerk sign-in page
│   ├── (auth)/sign-up/        # Clerk sign-up page
│   ├── (dashboard)/calendar/  # Calendar view
│   ├── (dashboard)/contacts/  # Contact management
│   ├── (dashboard)/requests/  # Scheduling requests
│   ├── (dashboard)/settings/  # Profile, tags, active hours
│   ├── (dashboard)/billing/   # Plan and subscription
│   ├── invite/[token]/        # Public guest RSVP page
│   └── api/webhooks/clerk/    # Clerk webhook handler
├── components/
│   ├── ui/                    # Button, Input, Modal, Badge, Toast, etc.
│   ├── layout/                # Sidebar, TopBar, MobileNav
│   ├── calendar/              # DayView, WeekView, MonthView, EventBlock, EventForm
│   ├── availability/          # AvailabilityTimeline, IncognitoPreview
│   ├── contacts/              # ContactList, PermissionEditor
│   ├── requests/              # RequestInbox, RequestCard, NewRequestForm
│   ├── presence/              # PresenceDot, PresenceIndicator
│   ├── tags/                  # ContextSwitcher, TagManager, TagBadge
│   └── guest/                 # GuestInvitePage, InviteManager
├── lib/
│   ├── api/                   # Typed API client, resource modules, query keys
│   ├── hooks/                 # React Query hooks, WebSocket hooks, usePresence
│   ├── stores/                # Zustand stores (tags, presence, UI, notifications)
│   └── utils/                 # cn(), date formatting, duration formatting
├── types/                     # TypeScript interfaces (mirrors backend API)
├── config/                    # Environment, constants
└── middleware.ts              # Clerk route protection
```

## Prerequisites

- Node.js >= 22.0.0
- A running [Syncro Backend](../SyncroBackend) instance
- A [Clerk](https://clerk.com) account

## Getting Started

**1. Install dependencies**

```bash
cd SyncroFrontend
npm install
```

**2. Configure environment**

```bash
cp .env.example .env
```

Edit `.env` with your Clerk keys and backend API URL.

**3. Start the dev server**

```bash
npm run dev
```

The app will be available at `http://localhost:3001`.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server with Turbopack HMR |
| `npm run build` | Production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint (Next.js rules) |
| `npm run format` | Format code with Prettier |
| `npm run typecheck` | Type-check without emitting |

## Documentation

| Document | Description |
|----------|-------------|
| [`docs/PROJECT_DESCRIPTION.md`](docs/PROJECT_DESCRIPTION.md) | Frontend feature overview and UX details |
| [`docs/TECH_STACK.md`](docs/TECH_STACK.md) | Technology choices and dependency list |
| [`docs/SPECIFICATIONS.md`](docs/SPECIFICATIONS.md) | Full spec (components, state, routing, accessibility, performance) |
| [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md) | Step-by-step build plan (148 tasks across 18 phases) |
| [`docs/TASKS.md`](docs/TASKS.md) | Checklist tracker for all tasks |

## License

ISC
