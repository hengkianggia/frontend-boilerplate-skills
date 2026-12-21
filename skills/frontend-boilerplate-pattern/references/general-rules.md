# General frontend rules

These rules adapt the original project's conventions for a new feature-based Next.js frontend. Follow the target repository and user's explicit instructions when they differ. The original guides contain additional historical examples; do not copy their product-specific assumptions without verification.

## Architecture and naming

For new projects, the App Router and feature modules in `src/feature` are defaults; preserve an existing project's routing and layout and respect explicit user choices. Place shared components, hooks, utilities and state where they can be reused across features. See [architecture](architecture.md). Keep route files focused on routing and compose views, containers and feature components where useful. Create only the layers needed. Use PascalCase for components, `use` prefixes for hooks, camelCase for functions and utilities, and the project's established directory conventions. Follow existing export and type conventions.

## Data and state

Separate API communication, server state, local UI state, URL state and shared client state according to the feature's needs. Reuse the target project's API client and respect its actual contracts and base URL. Define validation schemas where runtime validation is needed; handle loading, empty, failure and success states. Avoid inventing API endpoints, response data, authentication flows or error handling.

## UI and quality

Reuse the project's component system and design tokens. Use semantic HTML, labeled controls, keyboard access and appropriate ARIA; test responsive layouts and applicable themes. Add client boundaries only where required by the installed Next.js version. Consider performance and code splitting when justified. Keep server-only secrets out of client code, validate data at the relevant trust boundaries, and apply security controls based on the target system's architecture.

Write meaningful tests proportionate to the change using [testing guidance](testing.md). Preserve the project's formatting, linting, environment and Git conventions. Document changed setup and relevant public behavior. Do not assert a test or feature works without verifying it.
