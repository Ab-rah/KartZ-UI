# KartZ-UI · Project guide

The customer- and seller-facing web front end for the KartZ commerce platform: browse and search products, manage a cart, check out, view orders, and (as a seller) add and manage products. It talks to the KartZ Django REST API over JWT-authenticated requests.

[Open the README](./README.md)

## How the pieces fit together

CartContext keeps the drawer and page views in sync. The shared Axios client handles credentials and refresh. A displayed price or stock level can become stale while the shopper browses, so treat the checkout response as authoritative.

## Workflow and verification

Browse the catalogue. Choose a task.

| Decision | Yes | No |
| --- | --- | --- |
| Managing inventory? | Open the seller form | Add an item and review the cart |

### Suggested check

Compare the cart badge, drawer quantity and checkout summary after changing quantity. Verify seller access separately with a customer session. The API must enforce ownership.

## Package scripts

Use the package directory shown for each script.

- [package.json](./package.json) — `dev`, `build`, `start`, `lint`

## Route declarations

Paths are local to the declaring module. Check router prefixes and deployment base paths before calling an endpoint.

| Source | Route |
| --- | --- |
| [src/app/checkout/page.tsx](./src/app/checkout/page.tsx) | `/checkout` |
| [src/app/login/page.tsx](./src/app/login/page.tsx) | `/login` |
| [src/app/orders/page.tsx](./src/app/orders/page.tsx) | `/orders` |
| [src/app/page.tsx](./src/app/page.tsx) | `/` |
| [src/app/products/page.tsx](./src/app/products/page.tsx) | `/products` |
| [src/app/seller/add-product/page.tsx](./src/app/seller/add-product/page.tsx) | `/seller/add-product` |
| [src/app/seller/products/\[slug\]/edit/page.tsx](./src/app/seller/products/%5Bslug%5D/edit/page.tsx) | `/seller/products/[slug]/edit` |
| [src/app/seller/products/add/page.tsx](./src/app/seller/products/add/page.tsx) | `/seller/products/add` |
| [src/app/signup/page.tsx](./src/app/signup/page.tsx) | `/signup` |
| [src/app/test/page.tsx](./src/app/test/page.tsx) | `/test` |

## Source map

| Directory | Files |
| --- | --- |
| `.` | [next.config.ts](./next.config.ts) · [package.json](./package.json) |
| `src/app/checkout` | [page.tsx](./src/app/checkout/page.tsx) |
| `src/app` | [layout.tsx](./src/app/layout.tsx) · [page.tsx](./src/app/page.tsx) |
| `src/app/login` | [page.tsx](./src/app/login/page.tsx) |
| `src/app/orders` | [page.tsx](./src/app/orders/page.tsx) |
| `src/app/products` | [page.tsx](./src/app/products/page.tsx) |
| `src/app/seller/add-product` | [page.tsx](./src/app/seller/add-product/page.tsx) |
| `src/app/seller/products/[slug]/edit` | [page.tsx](./src/app/seller/products/%5Bslug%5D/edit/page.tsx) |
| `src/app/seller/products/add` | [page.tsx](./src/app/seller/products/add/page.tsx) |
| `src/app/signup` | [page.tsx](./src/app/signup/page.tsx) |
| `src/app/test` | [page.tsx](./src/app/test/page.tsx) |
| `src/components` | [CartDrawer.tsx](./src/components/CartDrawer.tsx) · [Navbar.tsx](./src/components/Navbar.tsx) · [Providers.tsx](./src/components/Providers.tsx) · [productForm.tsx](./src/components/productForm.tsx) |
| `src/contexts` | [CartContext.tsx](./src/contexts/CartContext.tsx) |
