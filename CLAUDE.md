# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Rocket.Chat is a large open-source TypeScript monorepo using Yarn Workspaces + Turbo. The main application is built on Meteor + React, backed by MongoDB, with optional microservices using Moleculer + NATS.

## Commands

All commands should be run from the repo root unless otherwise noted.

### Development

```bash
yarn dev          # Start all dev servers in parallel
yarn ms           # Start in microservices mode
```

### Build

```bash
yarn build        # Turbo build all packages
```

### Linting & Type Checking

```bash
yarn lint                          # Lint all packages (ESLint + StyleLint)
# From apps/meteor/:
yarn lint:fix                      # Auto-fix linting issues
yarn typecheck                     # TypeScript type check
```

### Testing

```bash
# From apps/meteor/:
yarn testunit                      # All unit tests (Jest + Mocha server)
yarn .testunit:jest                # Jest tests only
yarn .testunit:jest -- path/to/test.spec.ts    # Single Jest test file
yarn .testunit:jest -- --testNamePattern="pattern"  # Tests matching name
yarn .testunit:server              # Mocha server tests only
yarn testunit-watch                # Unit tests in watch mode
yarn testapi                       # Mocha API/integration tests
yarn test:e2e                      # Playwright E2E tests
yarn test:e2e -- path/to/test.spec.ts          # Single E2E test file
yarn test:e2e -- --grep "test name"            # E2E tests matching name
```

## Architecture

### Monorepo Layout

```
apps/meteor/          # Main Rocket.Chat application (Meteor + React)
apps/uikit-playground/
ee/apps/              # Enterprise microservices (account-service, ddp-streamer, presence-service, etc.)
ee/packages/          # Enterprise packages (license, federation-matrix, abac, omni-core-ee, etc.)
packages/             # 50+ shared OSS packages
```

### Key Shared Packages

- `@rocket.chat/core-typings` — TypeScript type definitions used across the entire system
- `@rocket.chat/core-services` — Service abstraction layer (service interfaces + broker)
- `@rocket.chat/models` — MongoDB data models and collection wrappers
- `@rocket.chat/rest-typings` — REST API request/response type definitions
- `@rocket.chat/apps-engine` — Apps/integrations extensibility framework
- `@rocket.chat/ui-kit` + `@rocket.chat/fuselage-ui-kit` — UI component libraries
- `@rocket.chat/message-parser` — Rocket.Chat message markup parser
- `@rocket.chat/ddp-client` — DDP (Meteor real-time protocol) client

### Main App Structure (`apps/meteor/`)

- `app/` — ~100 feature directories, each owning its server + client code (e.g., `app/livechat/`, `app/api/`, `app/authorization/`)
- `client/` — React frontend code (views, components, hooks, contexts)
- `server/` — Backend: services, methods (RPC), publications (real-time subscriptions), routes, cron jobs, lib utilities
- `ee/` — Enterprise edition feature overrides/extensions
- `lib/` — Shared utilities used by both client and server
- `tests/e2e/` — Playwright E2E tests using Page Object Model pattern
- `tests/unit/` — Jest (client) and Mocha (server) unit tests

### Data Flow

- **Real-time**: Meteor DDP subscriptions/publications → MongoDB oplog → client minimongo
- **REST**: Express HTTP routes under `app/api/`
- **Microservices**: Moleculer services communicate via NATS message broker (EE only)
- **Permissions**: Role-based access control via `app/authorization/`

### Tech Stack

- **Runtime**: Node.js 22, Meteor
- **Frontend**: React 18, React Query (TanStack), React Hook Form, Fuselage design system
- **Backend**: MongoDB, Express, Moleculer (microservices)
- **Schema validation**: Zod, Typia
- **Observability**: OpenTelemetry, Pino logging

## Testing Guidelines

### E2E Tests (Playwright)

- Test files live in `apps/meteor/tests/e2e/` with `.spec.ts` extension
- Use Page Object Model — reuse/extend objects from `apps/meteor/tests/e2e/page-objects/`
- Prefer semantic locators: `getByRole()`, `getByLabel()`, `getByText()`, `getByTitle()` — avoid `page.locator()`
- Use web-first assertions (`toBeVisible`, `toHaveText`) over manual waits
- Use `test.beforeAll`/`afterAll` for setup/teardown; `test.step()` for complex scenarios
- Tests must be isolated and safe to run in parallel

### Manual Test Case Format

When writing manual test cases, use this format:

```markdown
## Test Case: [Descriptive Title]
**Description**: [What is being tested]
**Preconditions**: [Required setup]
**Type:** [api/e2e/unit]

**Steps**:
1. [step 1]
2. [step 2]
**Expected Result**: [Specific, measurable outcome]
```

## Enterprise Edition

EE features are gated by license checks via `@rocket.chat/license`. Enterprise-only code lives in `ee/` directories. When modifying features that have EE variants, check both `apps/meteor/app/<feature>/` (OSS) and `apps/meteor/ee/<feature>/` (EE override).
