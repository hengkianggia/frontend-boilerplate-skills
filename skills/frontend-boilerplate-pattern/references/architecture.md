# Feature architecture

Adapt these conventions to the target repository and its existing code. Create only directories that the feature actually needs.

```text
src/
  app/                         # Next.js routes and layouts
  components/                  # reusable UI shared by features
  hooks/                       # shared hooks
  lib/                         # shared utilities and API infrastructure
  store/                       # shared client state
  feature/<feature>/
    models/                    # domain and API types
    schema/                    # validation schemas
    services/                  # API communication
    actions/                   # queries and mutations
    hooks/                     # feature-specific reusable logic
    components/                # feature UI
    container/                 # coordinates state, data and UI when useful
    view/                      # page composition
    constants/                 # feature constants and table columns
```

Keep route files focused on route concerns; compose views, containers and components according to their responsibilities. Follow existing API clients, endpoint contracts and error-handling patterns rather than assuming a specific backend URL or prefix. Keep server state in the project's query layer, URL state in the URL when appropriate, local UI state local, and shared state in a store only when needed.

Before creating a global hook, component, utility or store, check whether it already exists and whether reuse across features justifies placing it outside the feature. Use typed props and API models, accessible semantic controls, responsive layouts and the project's design tokens. Use client boundaries only where required; do not mark every component as a client component by default. Respect the installed framework's routing and async API rules.

Name components and views in PascalCase, hooks with the `use` prefix, and feature folders according to the target project's conventions. Follow its export patterns. Avoid scaffolding empty layers or adding generic boilerplate merely to match the tree. Test behavior and edge cases relevant to the change.
