# Shop Demo: Project Brief

## Purpose

Shop Demo is a compact portfolio application that demonstrates thoughtful Angular engineering through a realistic, intentionally small e-commerce workflow. It is a demonstration project, not a production SaaS product.

The repository and all project-facing materials are written in English. Project discussion and planning may happen in Polish.

## Intended reviewer takeaway

A reviewer should be able to understand the product goal, run the application locally, follow the main data flow, and see why the architecture fits the scope. The project should show sound decisions rather than a large feature count.

## Proposed initial scope

This is a proposal to refine before implementing domain features:

1. Browse a small product catalogue with search or category filtering.
2. Open a product detail view and add items to a cart.
3. Submit a validated demo checkout form that creates an order through the local mock API.
4. Review created orders in a small dashboard, with a filterable and paginated list and a detail view.

The initial checkout will not process a real payment. We will keep the final route and API contract small enough to document and exercise with Postman.

## Agreed technical direction

- Angular 22 with standalone components and client-side rendering.
- Nx integrated monorepo, kept small and organized around real feature boundaries.
- TypeScript, RxJS, Angular signals, and NgRx used where each has a clear role.
- Tailwind CSS with DaisyUI for styling.
- A local mock API for repeatable data and application states.
- A Postman collection and local environment under `postman/`, based on the agreed API contract.
- Stripe test mode is a possible final-stage extension.
- Server-side rendering (SSR) is out of scope.

## State-management principle

Signals are the default for component-local state and derived view values. NgRx Store may be used for a feature whose state must be shared across routes or coordinated with asynchronous API work. Components may read NgRx selectors as signals. The same state must not be duplicated in a local signal and the global store.

## Quality and documentation principles

- Keep each view, library, and abstraction justified by a concrete responsibility.
- Document important decisions with their context, alternatives, and trade-offs.
- Show loading, empty, validation, and error states for the agreed workflows.
- Add focused tests after the behavior and boundaries are defined; use readable BDD scenarios for the key user journeys.
- Keep the README, Jira backlog, architecture map, API contract, Postman collection, and commit history aligned.

## Open scope decision

Confirm or revise the proposed workflows before implementation. In particular, decide whether the order-review dashboard is part of the first milestone or a later extension.
