# Architecture Overview

**Status:** Planning baseline for the first MVP. Revise this map when a concrete implementation decision changes the flow.

## System map

```mermaid
flowchart LR
  Shopper[Shopper] --> Routes[Angular standalone routes]
  Operator[Shop operator] --> Routes

  subgraph ShopApp[apps/shop: client-rendered Angular application]
    Routes --> Catalog[Product catalogue]
    Routes --> Product[Product details]
    Routes --> Checkout[Cart and demo checkout]
    Routes --> Orders[Order dashboard, list, and details]

    Catalog --> LocalSignals[Signals: view-local state and derived values]
    Product --> CartState[NgRx Store: shared cart and order workflow]
    Checkout --> CartState
    Orders --> CartState
    CartState --> Effects[NgRx Effects and RxJS]
    Effects --> DataAccess[Shop data-access services]
    DataAccess --> Http[Angular HttpClient]
    CartState -. selectSignal selectors .-> StoreSignalReads[Store state read as signals]
    StoreSignalReads --> Checkout
    StoreSignalReads --> Orders
  end

  Http --> Api[apps/api: local mock API]
  Postman[postman: collection and local environment] --> Api
  Api --> SeedData[Deterministic demo data]
  Catalog -. Tailwind CSS and DaisyUI .-> SharedUI[Shared presentation components]
  Product -.-> SharedUI
  Checkout -.-> SharedUI
  Orders -.-> SharedUI
```

## Proposed route map

| Route | Responsibility |
| --- | --- |
| `/products` | Searchable and filterable product catalogue |
| `/products/:productId` | Product details and add-to-cart action |
| `/checkout` | Cart summary and validated demo checkout form |
| `/admin/orders` | Order summary, filters, and paginated order list |
| `/admin/orders/:orderId` | Order details |

Routes should be lazy-loaded by feature where that meaningfully improves the boundary. Keep shared layout and navigation in the shop application shell.

## Workspace responsibilities

- `apps/shop` composes routes and application-level providers; feature behavior belongs in feature libraries.
- `apps/api` provides deterministic local HTTP responses for the demo.
- `packages/shop/data` owns HTTP access and API mapping.
- `packages/shop/feature-*` owns route-level product and order workflows.
- `packages/shop/shared-ui` owns reusable presentation elements built with Tailwind CSS and DaisyUI.
- `packages/shared/models` holds domain and API types only when they are genuinely shared.
- `postman/` contains the API collection, a local environment without secrets, and import/run instructions.

## State and data flow

1. A route component dispatches an event or invokes a feature action.
2. Signals hold local presentation state, such as a selected tab or a derived total.
3. NgRx Store owns only state that must be shared across routes, such as the cart/order workflow. Components read selectors with `selectSignal`; the store remains the single source of truth for that state.
4. NgRx Effects use RxJS to call data-access services and represent loading, success, and failure outcomes.
5. Data-access services use `HttpClient` to call the local mock API.
6. The API returns deterministic demo data so loading, empty, success, and error states can be exercised consistently.

Do not duplicate a Store value into a writable component signal. Keep forms local to their route unless a real cross-route requirement appears.

## API contract proposal

- `GET /api/products`
- `GET /api/products/:productId`
- `POST /api/orders`
- `GET /api/orders`
- `GET /api/orders/:orderId`

The final request and response shapes will be agreed before the Postman collection is created.

## Constraints

- Client-side rendering only; SSR is out of scope.
- Checkout creates a demo order and does not take payment in the initial MVP.
- Stripe test mode is a separate final-stage extension.
- Use Cucumber for a small number of readable end-to-end BDD journeys and focused unit tests for business logic; do not generate tests for every component.
