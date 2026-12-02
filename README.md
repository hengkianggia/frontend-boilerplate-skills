# Frontend boilerplate pattern

An agent skill for setting up and developing feature-based Next.js frontends using the supplied architecture and testing conventions. It provides instructions, not a prebuilt application or a guarantee that generated code passes tests.

## Install

```sh
npx skills add hengkianggia/frontend-boilerplate-skills --skill frontend-boilerplate-pattern
```

## Install locally

From another project on the same computer (PowerShell):

```powershell
npx skills add "C:\DATA CODING\SKILLS\skills\frontend-boilerplate-pattern" --skill frontend-boilerplate-pattern
```

The local path example applies when the source is available on the same computer.

## Example prompts

- Use `frontend-boilerplate-pattern` to set up a TypeScript Next.js project for an inventory app, with Vitest and Playwright.
- Use `frontend-boilerplate-pattern` to add a product list and form, following the existing API contract and testing relevant states.

The skill selects needed dependencies and asks the agent to check latest stable releases and compatibility. Its reference guides include historical Studilo examples; target project requirements and current framework documentation take priority. Mocked E2E flows do not validate live backend integration.

## Publication

The skill is already under `skills/frontend-boilerplate-pattern/`. Review the reference material and ownership, select an appropriate license, add the actual public repository address, and verify installation from that source. No license is asserted by this draft; the owner must choose one before publishing.
