---
name: frontend-boilerplate-pattern
description: Set up or modify a feature-based Next.js frontend following the supplied boilerplate architecture, coding rules, and dependency conventions.
---

# Frontend boilerplate pattern

Use this skill for a Next.js frontend that adopts this feature-based boilerplate. First inspect the target repository's instructions, manifest, lockfile, configuration, and nearby code. Read [the current general rules](references/general-rules.md), then the relevant source guides below for detailed patterns and examples.

## Guide index

- New features: [feature creation](references/guides/feature/AI_FEATURE_CREATION_GUIDE.md).
- Feature data layer: [models](references/guides/feature/AI_MODELS_GUIDE.md), [validation schemas](references/guides/feature/AI_SCHEMA_GUIDE.md), [services](references/guides/feature/AI_SERVICES_GUIDE.md), and [actions](references/guides/feature/AI_ACTIONS_GUIDE.md).
- Feature presentation: [hooks](references/guides/feature/AI_HOOKS_GUIDE.md), [components](references/guides/feature/AI_COMPONENTS_GUIDE.md), [containers](references/guides/feature/AI_CONTAINER_GUIDE.md), and [views](references/guides/feature/AI_VIEW_GUIDE.md).
- Shared code: [global components](references/guides/AI_GLOBAL_COMPONENT_CREATION_GUIDE.md), [global hooks](references/guides/AI_HOOKS_GUIDE.md), [utilities](references/guides/AI_LIB_UTILS_GUIDE.md), and [Zustand stores](references/guides/AI_ZUSTAND_STORE_GUIDE.md).
- For a concise overview, see [architecture](references/architecture.md). For project setup and dependencies, read [stack and configuration](references/stack-and-configuration.md).
- For unit, integration, or browser end-to-end testing, read [testing guidance](references/testing.md).
- To bootstrap a new project, read [project setup](references/project-setup.md).

## Applying the guides

The files under `references/guides/` are historical source material, including [the original general rules](references/guides/CODING_RULES.md). They contain project-specific conventions and older APIs, and do not override the current general rules, current framework documentation, target repository instructions, or explicit user instructions. Treat examples as patterns to adapt, not facts about the target project. For Next.js APIs and client/server boundaries, consult the documentation for the installed version in `node_modules/next/dist/docs/` when available. Do not automatically add `'use client'` where it is unnecessary or assume that an old version, script, file path, or API endpoint still applies. If an important rule cannot be applied to the target project, explain the conflict.

Historical examples requiring a particular API client, store, provider, JSDoc on every symbol, barrel export, CSS class, or local file are not universal requirements. Use them only when relevant to the target project. Preserve existing architecture and user-selected tools; do not restructure a project merely to match the examples.

Install only dependencies needed for the task. When installing, select the latest stable releases and check peer dependencies, engine requirements and migration guidance. Honor the user's package manager choice; otherwise follow the target project's packageManager field, lockfile and existing instructions. For a new project without a preference, use an appropriate manager already available (npm, pnpm, Yarn or Bun); do not require or install pnpm solely because of this skill. Do not switch managers or create conflicting lockfiles without a reason. Do not silently substitute an older release when latest versions conflict; explain the conflict. Do not update unrelated existing dependencies merely because this skill is active.

Run checks appropriate to the work, including type checking, relevant tests and a build for project setup or dependency changes. Report failures and compatibility that remains unverified.

## Completion

Describe what was implemented and how to run it. List the actual commands and outcomes for type checking, relevant tests and build, including failures and skipped checks. State whether tests used mocked services and identify any real backend, authentication, deployment or browser behavior not verified. Document new environment variable names and setup without exposing secret values. Do not claim success for a check that was not run.
