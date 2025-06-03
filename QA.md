# Testing Strategy and Results - MenuMaker Project

## 1. Testing Objectives

**Tested Artifacts:**
* **Backend:** NestJS modules and services, GraphQL resolvers, Prisma integration and database connectivity.
* **Frontend:** React components, business logic in hooks and forms, GraphQL API integration.
* **API Interface:** GraphQL contract between frontend and backend.

**Testing Levels:**
* **Unit tests:** Testing isolated functions, methods, and components (both backend and frontend).
* **Integration tests:** Testing interactions between modules (e.g., services + Prisma, components + hooks).
* **End-to-end (e2e) tests:** Testing complete workflows from UI to database, simulating user behavior.

## 2. Testing Process

**Application Timing in SDLC:**
* **Unit tests:** Written and executed continuously throughout development, with every feature modification.
* **Integration tests:** After implementing main modules, to verify interactions between components.
* **E2E tests:** After complete application integration, before delivery, to validate critical workflows.

**Automation:** Tests will be integrated into the CI pipeline, running automatically on every push/PR. In the meantime, because the team is small we're running the tests locally before pushing to the main branch

## 3. Testing Methods and Justification

* **Unit testing:**: tests correctness of individual logic, rapidly detects regressions
   * **Backend:** Using Jest for testing NestJS services, resolvers, and utilities.
   * **Frontend:** Using Jest and Testing Library for React components and hooks.


* **Integration testing:** tests: proper module collaboration, prevents integration errors
   * **Backend:** Tests service interactions with Prisma and database (mock or test DB).
   * **Frontend:** Tests component integration with hooks and GraphQL API (mock Apollo).

* **End-to-end (e2e) testing:**: application functionality as a whole, from end-user perspective
   * Using Cypress to simulate real user actions in UI, verifying backend responses and persistent changes.


## 4. Testing Results – Observations

* **Unit tests:**
   * Most functions and components have good coverage.
   * Validation bugs and edge cases were identified and remediated.

* **Integration tests:**
   * Highlighted synchronization issues between services and data model.
   * Minor incompatibilities between frontend and GraphQL contract were discovered and remediated.

* **E2E tests:**
   * Main workflows (authentication, menu creation, menu viewing) function correctly.
   * UX issues and state synchronization problems between frontend and backend were identified and addressed.

**Conclusion:** Through the combined application of unit, integration, and e2e tests, coverage of critical functionalities was ensured with early defect detection, increasing the quality and stability of the MenuMaker project.


In conclusion, the testing prevented errors and ensured that our app doesn't regress when implementing new features.