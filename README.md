# LedgerZ — Frontend

A light, serif-and-blue console built with **Next.js 16 (App Router)**, **TypeScript**, **Tailwind CSS**, and **shadcn/ui**, serving as the client for the [ledgerz-backend](#) — a role-based, maker-checker ledger API with an audit trail and a request-to-join access model.

The design leans toward a calm finance-desk feel rather than a typical dashboard template: Playfair Display serif headings over Inter body text, a single blue accent, soft rounded cards, and a floating pill nav — built to feel like a system of record, not a SaaS marketing shell.

---

## Features

- **One login, three completely different dashboards** — `/dashboard` renders `MakerDashboard`, `ManagerDashboard`, or `AdminDashboard` based on the authenticated user's role, so each role only ever sees the actions the API would actually let them take.
- **No public sign-up — a request form instead** — `/request-access` lets someone ask for an account with a name, email, and requested role. There's no password field here on purpose: the account doesn't exist yet, and won't until a manager approves the request.
- **Maker workflow** — submit new entries, track their own submissions through `submitted → approved/rejected`, and resubmit a rejected entry with corrected details, all from one tabbed view.
- **Manager workflow** — approve or reject pending entries (rejection requires a reason), edit or soft-delete existing entries, review the pending access-request queue, and resolve objections raised against entries — all as separate tabs in one dashboard rather than separate pages.
- **Admin workflow** — raise an objection against any entry as a flag for the manager to act on, and browse the full objection history.
- **Real filtering, not client-side guesswork** — the transactions table filters by category, status, and date range through actual query params sent to the API (`/entries?category=...&status=...`), backed by a small Zustand store so filter state survives navigation.
- **A month-to-date overview that's actually computed** — cash in, cash out, net flow, and category breakdown come straight from the backend's `/overview` endpoint and render as real charts (Recharts), not a static mock.
- **Auth state that survives a refresh** — the JWT and user object live in a Zustand store persisted to storage; `ProtectedRoute` waits for that store to rehydrate before deciding whether to redirect to `/login`, so a logged-in user never gets bounced on a hard reload.
- **A 401 anywhere logs you out** — the shared `apiFetch` wrapper checks every response; a `401` on an authenticated request clears the auth store immediately rather than letting the app keep sending a dead token.
- **Per-page metadata** — every route ships its own title via a small server-component `layout.tsx`, since the pages themselves are all client components managing form state and can't export Next.js `metadata` directly.
- **Server data via React Query, everywhere** — every list, dashboard stat, and filtered table is a `useQuery`/`useMutation` pair with query-key invalidation on mutation, so approving an entry or resolving an objection updates every view that depends on it without a manual refetch.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| Server state | TanStack Query |
| Client/auth state | Zustand (with `persist`) |
| Charts | Recharts |
| Icons | lucide-react |

---

## Data & Auth Flow

### Where the token lives

Login returns a JWT and a user object in the JSON response body. Both are written into a single Zustand store (`useAuthStore`) with the `persist` middleware, so they survive a page reload without a separate rehydration dance to write. There's no refresh token and no cookie in this app — the backend issues one 1-day access token per login, held client-side for that token's lifetime.

### The fetch wrapper

Every request to the backend goes through one function, `apiFetch`:

1. Pulls the current token straight out of the Zustand store (not React state or props), so it's always the latest value even inside code that isn't a component.
2. Attaches it as `Authorization: Bearer <token>` when present.
3. On any non-OK response, throws with the backend's own `message` field, so error text on-screen always matches what the API actually said — no generic "Something went wrong" fallback swallowing real detail.
4. On a `401` with a token present, calls `logout()` on the auth store immediately — a dead or expired token clears itself out instead of quietly failing request after request.

### Route protection and role gating

`ProtectedRoute` wraps every page under `(protected)`. It waits for `hasHydrated` before making any redirect decision — checking `token`/`user` before the persisted store has finished loading would incorrectly treat every hard refresh as "logged out" for a frame. Once hydrated:

- No token/user → redirect to `/login`.
- A page passing `allowedRoles` whose current user isn't in that list → redirect back to `/dashboard`.

`/dashboard` itself doesn't gate by role — it *branches* by role, rendering a different component per `user.role` so there's exactly one URL to remember regardless of who's logged in.

### Why per-route `layout.tsx` files

Every page in this app is a client component (`"use client"`), since each one manages real form state, filters, or mutations. Next.js only allows server components to export `metadata`. Rather than restructure every page, each route gets a small server-component `layout.tsx` that exports just the title and renders `{children}` — a standard, low-footprint pattern for exactly this situation.

---

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set up environment variables

Create a `.env.local` in the project root:

```bash
NEXT_PUBLIC_API_URL=http://localhost:5000
```

`NEXT_PUBLIC_API_URL` points the client at the backend directly (no rewrite proxy in front of it), so it needs to be a fully-qualified, publicly reachable URL once deployed.

### 3. Run locally

```bash
npm run dev
```

Visit `http://localhost:3000`. The backend must be running separately on the URL set in `NEXT_PUBLIC_API_URL`.

### 4. Build for production

```bash
npm run build
```

---

## Project Structure

```
src/
├── app/
│   ├── layout.tsx                 Root layout — fonts, global metadata, QueryProvider
│   ├── page.tsx                    Entry redirect
│   ├── login/                       Sign-in
│   ├── request-access/               Request an account (no password — nothing exists yet)
│   └── (protected)/
│       ├── layout.tsx                 Wraps children in ProtectedRoute + AppNav
│       ├── dashboard/                  Branches to Maker/Manager/AdminDashboard by role
│       ├── transactions/                Filterable ledger table (category/status/date)
│       └── overview/                    Month-to-date cash flow, charts, category totals
├── components/
│   ├── dashboard/
│   │   ├── MakerDashboard.tsx          Submit + track own entries, resubmit rejections
│   │   ├── ManagerDashboard.tsx        Approve/reject/edit/delete, access requests, objections
│   │   └── AdminDashboard.tsx          Raise objections, browse objection history
│   └── ui/                          AppNav, ProtectedRoute, StatusBadge, SegmentedTabs, ConfirmDialogHost, shadcn primitives
├── lib/
│   ├── api/                         One typed module per resource (auth, entries, objections, accessRequests, overview) — all routed through client.ts
│   ├── api/client.ts                  The single apiFetch wrapper — headers, auth, error normalization, 401 handling
│   ├── hooks/                       useEntries, useOverview — thin React Query wrappers
│   ├── stores/
│   │   ├── authStore.ts               Persisted user + token
│   │   ├── filterStore.ts             Transactions-page filter state
│   │   └── confirmStore.ts            Drives the global confirm dialog
│   └── formatters.ts                Currency/date display helpers
```

### Why one API module per resource

`lib/api/entries.ts`, `objections.ts`, `accessRequests.ts`, and `overview.ts` each export plain typed functions (`createEntry`, `getEntries`, `approveEntry`, …) rather than one shared API client class. Every one of them is just a thin call into `apiFetch`, which keeps the resource-specific typing (entry categories, objection shape, etc.) colocated with the calls that use it, instead of centralized in a single generic file.

---

## Deployment

1. Push to GitHub.
2. Deploy to Vercel, Netlify, or any Next.js-compatible host — no server-side proxy config is required since the client talks to the backend directly via `NEXT_PUBLIC_API_URL`.
3. Set `NEXT_PUBLIC_API_URL` to the live backend URL in your host's environment variable settings.
4. Deploy.

---

## Roadmap Status

- [x] Auth — login, persisted session, protected routes, role-based dashboard branching
- [x] Maker dashboard — create, track, resubmit entries
- [x] Manager dashboard — approve/reject/edit/delete entries, access-request review, objection resolution
- [x] Admin dashboard — raise and browse objections
- [x] Transactions — filterable ledger table
- [x] Overview — month-to-date cash flow with charts
- [x] Request-access flow — public request form → manager review
- [x] Deployment-ready build

Explicitly out of scope for this build: OAuth/social login, in-app notifications, file attachments on entries.
