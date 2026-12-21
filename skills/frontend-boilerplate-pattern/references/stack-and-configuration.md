# Stack and configuration

This is a starting profile derived from the Studilo frontend manifest and configuration, not a requirement to install every package. Versions change: query the npm registry for the current stable release and inspect official peer and engine requirements before installation. Do not hard-code this project's historical version numbers into new projects.

## Minimum foundation

For a new TypeScript Next.js App Router project, install `next`, `react`, `react-dom`, `typescript`, `@types/node`, `@types/react`, and `@types/react-dom`. Match compatible React, Next.js and type versions. Add `tailwindcss` and the appropriate integration for the chosen build tool when using the project's styling conventions. Respect the user's choice of npm, pnpm, Yarn or Bun; otherwise follow existing project configuration or use an appropriate available manager for a new project. Maintain the chosen manager's lockfile according to project instructions; never require pnpm solely because of this skill.

The source project uses strict TypeScript, `moduleResolution: bundler`, the Next.js TypeScript plugin and the `@/*` alias to `./src/*`. Its PostCSS configuration uses `@tailwindcss/postcss`. Inspect the current framework and Tailwind documentation before generating configuration; avoid copying obsolete options. Keep `src/app` for routes and `src/feature` for feature modules.

## Add when the feature needs it

- Server data and HTTP: `@tanstack/react-query`, `axios`.
- Forms and validation: `react-hook-form`, `zod`, `@hookform/resolvers`.
- Client-wide state: `zustand`; URL state: `nuqs`.
- UI primitives and class composition: `radix-ui` or the required Radix packages, `class-variance-authority`, `clsx`, `tailwind-merge`; icons: `lucide-react`; notifications: `sonner`.
- Tables: `@tanstack/react-table`. Motion: `gsap`, `@gsap/react`, or `lenis` as appropriate.
- Rich content: `dompurify` for sanitization, `erl-mathtextx-editor` for the project-specific math editor. Check whether the editor is suitable and available to the target project before choosing it.
- Studilo integrations: `@hengkianggia/sso-erlangga` and Brightcove loaders are application-specific; only install and configure them if the project requires and can access those integrations.
- Testing when needed: `vitest`, `@vitejs/plugin-react`, `jsdom`, the relevant `@testing-library/*` packages, and `@playwright/test` for end-to-end tests. Configure test aliases, environment and browser setup against the versions installed.
- Linting and formatting: `eslint`, matching `eslint-config-next`, and optionally `prettier` and `prettier-plugin-tailwindcss`. Check current version compatibility and supported CLI commands; do not assume an old `next lint` script works.

These packages serve different purposes and are not all mandatory for every application. Prefer existing, compatible dependencies when changing an established project; introduce a new dependency only when the task requires it.

## Dependency changes

Check the latest stable version, engines, peers, security advisories and breaking changes. Install required packages at their latest stable versions using the target package manager, update its lockfile, and run the relevant build and tests. If latest releases conflict, report the precise blocker rather than forcing incompatible peers or bypassing TLS verification. Review package-specific overrides before applying them; do not copy overrides from another project without verifying their need and compatibility. Do not assume an audit finding can be suppressed to achieve a clean result.
