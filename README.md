# Shop Demo

A small portfolio project built with Angular 22 and Nx. Its purpose is to demonstrate clear frontend architecture and well-reasoned engineering decisions through a focused online-store experience.

The exact user workflows and API contract will be agreed before feature work begins. This repository is intentionally a demo, not a production SaaS product.

## Current direction

- Angular standalone components with client-side rendering. SSR is out of scope.
- Nx integrated monorepo with a small Angular application and a local mock API.
- TypeScript, RxJS, and signals, with NgRx reserved for state that benefits from a shared feature store.
- Tailwind CSS with DaisyUI for styling.
- A Postman collection will live in the `postman/` directory once the API contract is agreed.
- Stripe is a possible final-stage demonstration and will remain separate from the initial application scope.

## Workspace

- `apps/shop` — Angular storefront.
- `apps/api` — local mock API.
- `packages/` — Nx libraries used by the application and API.

## Run locally

Requirements: Node.js 24.15 or newer in the Node 24 line, and npm.

```bash
 npm install
 npx nx serve shop
```

The shop target starts the local API as a dependency and proxies API requests for local development. To start the API separately, run `npx nx serve api`.

Use `npx nx graph` to explore the workspace project graph.

## Project documents

- [Project brief](docs/project-brief.md)
- [Architecture overview](docs/architecture-overview.md)
