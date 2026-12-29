# KartZ Storefront — E-commerce Web UI

The customer- and seller-facing web front end for the KartZ commerce platform: browse and search products, manage a cart, check out, view orders, and (as a seller) add and manage products. It talks to the KartZ Django REST API over JWT-authenticated requests.

![KartZ storefront home page](docs/screenshot.png)

> Live demo: https://kart-z-ui.vercel.app/

[Project guide and source map](./project.md)

## Implementation notes

A token expiry can affect several requests at once. The Axios interceptor uses a refresh flag, a retry marker and a pending queue. Test one failed refresh with two pending requests and check that neither remains unresolved.

[Inspect api.ts](./src/lib/api.ts)

## Features

- **Storefront** — product catalogue with category filtering and search, product cards with wishlist toggling.
- **Cart** — global cart state via React Context, synced with the API (add, update quantity, remove) with a slide-out cart drawer.
- **Auth** — sign-up/login against the API's JWT endpoints; Axios interceptors attach the access token and transparently refresh it on expiry (with a request queue while refreshing).
- **Orders** — order history page for the signed-in user.
- **Seller tools** — add-product form and seller product management pages.
- **Checkout** — mock payment flow producing an itemised receipt (no real payment provider wired up yet).

## Architecture

![KartZ-UI — Architecture](docs/diagrams/readme-1.png)

[Open full-size diagram](docs/diagrams/readme-1.png) · [Mermaid source](docs/diagrams/readme-1.mmd)

## Workflow and verification

![KartZ-UI — Workflow and verification](docs/diagrams/readme-2.png)

[Open full-size diagram](docs/diagrams/readme-2.png) · [Mermaid source](docs/diagrams/readme-2.mmd)

**Suggested check** — Compare the cart badge, drawer quantity and checkout summary after changing quantity. Verify seller access separately with a customer session. The API must enforce ownership.

## Tech stack

Next.js 15 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Axios · TanStack React Query · Lucide icons · date-fns

## Getting started

```bash
npm install
npm run dev        # http://localhost:3000
```

The API base URL is set in `src/lib/api.ts` and currently points at the deployed KartZ backend; point it at `http://localhost:8000/api` to develop against a local backend.

## Project structure

```
src/app/         routes: products, checkout, orders, login, signup, seller/*
src/components/  Navbar, CartDrawer, product form, providers
src/contexts/    CartContext (cart state + API sync)
src/lib/         api.ts (Axios + JWT refresh), queryClient.ts
```

## Status & limitations

- Checkout payment is **mocked** in the UI; the backend likewise records a mock payment. No real money moves.
- Tokens are stored in `localStorage` — convenient for a demo; a production build should prefer httpOnly cookies.
- Companion repo: **KartZ** (Django REST backend).
