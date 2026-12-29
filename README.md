# KartZ Storefront — E-commerce Web UI

The customer- and seller-facing web front end for the KartZ commerce platform: browse and search products, manage a cart, check out, view orders, and (as a seller) add and manage products. It talks to the KartZ Django REST API over JWT-authenticated requests.

![KartZ storefront home page](docs/screenshot.png)

> Live demo: https://kart-z-ui.vercel.app/

[Project guide and source map](./project.md)

## Features

- **Storefront** — product catalogue with category filtering and search, product cards with wishlist toggling.
- **Cart** — global cart state via React Context, synced with the API (add, update quantity, remove) with a slide-out cart drawer.
- **Auth** — sign-up/login against the API's JWT endpoints; Axios interceptors attach the access token and transparently refresh it on expiry (with a request queue while refreshing).
- **Orders** — order history page for the signed-in user.
- **Seller tools** — add-product form and seller product management pages.
- **Checkout** — mock payment flow producing an itemised receipt (no real payment provider wired up yet).

## Architecture

```mermaid
flowchart TD
    B[Browser] --> NX[Next.js App Router pages]
    NX --> CTX[CartContext]
    NX --> AX[Axios client<br/>JWT + refresh interceptor]
    CTX --> AX
    AX --> API[KartZ Commerce API<br/>Django REST + SimpleJWT]
    AX -.-> LS[(localStorage tokens)]
```

## Workflow and verification

```mermaid
flowchart TD
    A(["Browse the catalogue"]) --> B["Choose a task"]
    B --> C{"Managing inventory?"}
    C -->|Yes| D["Open the seller form"]
    C -->|No| E["Add an item and review the cart"]
    style A fill:#164e63,color:#fff,stroke:#0891b2
    style C fill:#fef3c7,color:#78350f,stroke:#b45309
```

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
