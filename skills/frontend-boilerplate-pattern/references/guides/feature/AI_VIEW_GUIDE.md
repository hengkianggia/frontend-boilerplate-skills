# AI Assistant Instructions: Creating Views in `/src/feature/*/view`

## Purpose

This instruction guides AI assistants on how to create view components in the `/src/feature/*/view` directory according to the project's established patterns and conventions.

## Context

The `/src/feature/*/view` directory contains top-level page view components that represent complete screen views or pages within the application. 

In our Next.js App Router architecture:
- Route pages (`/src/app/**/page.tsx`) serve as thin route handlers responsible for metadata, async route param resolution (`params`, `searchParams`), and layout boundaries.
- View components (`/src/feature/{feature-name}/view/{Name}View.tsx`) serve as the main screen representation. They receive props from `page.tsx`, define the overall page layout/structure, and orchestrate the feature's containers (`/container`) and components (`/components`).

```
Next.js App Router (src/app/**/page.tsx)
          │  (resolves metadata & async params)
          ▼
Feature View (src/feature/*/view/*View.tsx)
          │  (orchestrates layout, page wrapper, and spacing)
          ▼
Feature Container (src/feature/*/container/*Container.tsx)
          │  (orchestrates feature logic, queries, and components)
          ▼
Feature Components & UI (src/feature/*/components, src/components/ui)
```

---

## View Creation Process

### Step 1: Assess View Suitability

Before creating a view in `/src/feature/*/view`, verify that:
- It represents a full-page screen, major tab, or distinct view state reachable via a route.
- It acts as the bridge connecting the Next.js page route to feature containers/components.
- It defines the outer page layout (margins, max-widths, flex/grid wrappers, responsive column splits).
- It does **not** contain heavy business logic, form state, or low-level DOM primitives (those belong in `hooks/`, `container/`, or `components/`).

### Step 2: Check for Existing Views

- Inspect `/src/feature/{feature-name}/view` for existing views to maintain consistency.
- Look at similar features under the same domain (e.g., `guru`, `siswa`, `kepala-sekolah`).
- Reuse existing container components rather than duplicating layout logic.

### Step 3: Determine View Type

Categorize the view by its role:
1. **Standard / Index View**: Renders the primary list or overview page for an entity (e.g., `GuruKelasView.tsx`, `TugasView.tsx`, `UjianView.tsx`).
2. **Detail / Parameterized View**: Renders details for an entity by accepting ID or slug props (e.g., `GuruKelasDetailView.tsx`, `UjianDetailView.tsx`, `TugasDetailView.tsx`).
3. **Dashboard / Multi-Container View**: Combines multiple containers (e.g., left content + right sidebar) in responsive splits (e.g., `GuruDashboardView.tsx`, `LmsDashboardView.tsx`).
4. **Interactive / Live View**: Handles interactive live sessions like exams or simulations (e.g., `ExamLiveView.tsx`).
5. **Standalone / Direct View**: Direct view layout without an intermediate container when structure is simple or specialized (e.g., `LoginView.tsx`).

---

### Step 4: View Implementation Requirements

#### 4.1 File & Export Conventions
- **File Name**: PascalCase ending with `View.tsx` (e.g., `GuruKelasView.tsx`, `UjianDetailView.tsx`).
- **Export Pattern**: Export both the named function component and the default export:
  ```tsx
  export function {Entity}View({ ... }: {Entity}ViewProps) { ... }
  export default {Entity}View;
  ```
- **Props Interface**: Define and export `{ViewName}Props` (e.g., `export interface GuruKelasDetailViewProps`).
- **Index Re-export**: Always re-export all views in `src/feature/{feature-name}/view/index.ts` and in the feature root `src/feature/{feature-name}/index.ts`.

#### 4.2 Directive (`"use client"` vs Server View)
- Add `"use client"` at the top if the view uses React hooks, client state, client callbacks, or directly nests client components requiring client context.
- Can omit `"use client"` if the view acts purely as a Server Component wrapper passing server-resolved props to client containers or suspense boundaries.

---

### Step 5: View Code Templates

#### 5.1 Standard Container-Delegation View
Used when the page maps directly to a single feature container:

```tsx
// File: /src/feature/{feature-name}/view/{Entity}View.tsx
"use client";

import { {Entity}Container } from "../container";
import { cn } from "@/lib/utils";

export interface {Entity}ViewProps {
  className?: string;
}

export function {Entity}View({ className }: {Entity}ViewProps) {
  return (
    <div
      className={cn("mx-auto flex w-full flex-col items-start gap-4", className)}
      data-name="{Entity} View"
    >
      <div className="flex w-full min-w-0 flex-1 flex-col">
        <{Entity}Container />
      </div>
    </div>
  );
}

export default {Entity}View;
```

#### 5.2 Parameterized / Detail View
Used when the page requires IDs or params from the route:

```tsx
// File: /src/feature/{feature-name}/view/{Entity}DetailView.tsx
"use client";

import { {Entity}DetailContainer } from "../container/{Entity}DetailContainer";
import { cn } from "@/lib/utils";

export interface {Entity}DetailViewProps {
  id: string | number;
  className?: string;
}

export function {Entity}DetailView({
  id,
  className,
}: {Entity}DetailViewProps) {
  return (
    <div className={cn("mx-auto w-full", className)}>
      <{Entity}DetailContainer id={id} />
    </div>
  );
}

export default {Entity}DetailView;
```

#### 5.3 Multi-Container / Dashboard View
Used when orchestrating multiple containers (e.g. main content + sidebar):

```tsx
// File: /src/feature/{feature-name}/view/{Feature}DashboardView.tsx
import { {Feature}LeftContainer, {Feature}RightContainer } from "../container";
import { cn } from "@/lib/utils";

export interface {Feature}DashboardViewProps {
  className?: string;
}

export function {Feature}DashboardView({ className }: {Feature}DashboardViewProps) {
  return (
    <div
      className={cn(
        "mx-auto flex w-full flex-col items-start gap-4 xl:flex-row",
        className
      )}
    >
      <div className="flex w-full min-w-0 flex-1 flex-col">
        <{Feature}LeftContainer />
      </div>

      <div className="flex w-full shrink-0 flex-col xl:w-85">
        <{Feature}RightContainer />
      </div>
    </div>
  );
}

export default {Feature}DashboardView;
```

#### 5.4 Suspense-Wrapped View
Used when child containers consume `useSearchParams()` or require a suspense boundary:

```tsx
// File: /src/feature/{feature-name}/view/{Entity}View.tsx
import { Suspense } from "react";
import { {Entity}Container } from "../container";
import { cn } from "@/lib/utils";

export interface {Entity}ViewProps {
  className?: string;
}

export function {Entity}View({ className }: {Entity}ViewProps) {
  return (
    <div className={cn("w-full", className)}>
      <Suspense fallback={null}>
        <{Entity}Container />
      </Suspense>
    </div>
  );
}

export default {Entity}View;
```

---

### Step 6: Integration with Next.js App Router (`src/app/**/page.tsx`)

Next.js 15 uses asynchronous `params` and `searchParams`. The `page.tsx` file should stay lightweight:

```tsx
// File: /src/app/{role}/{feature}/[id]/page.tsx
import { Metadata } from "next";
import { {Entity}DetailView } from "@/feature/{feature-name}";

interface PageProps {
  params: Promise<{ id: string }>;
  searchParams?: Promise<{ tab?: string }>;
}

export const metadata: Metadata = {
  title: "Detail {Entity} - LMS Studilo",
  description: "Halaman detail {entity} pada LMS Studilo",
};

export default async function {Entity}DetailPage({
  params,
  searchParams,
}: PageProps) {
  const resolvedParams = await params;
  const resolvedSearchParams = searchParams ? await searchParams : {};

  return (
    <{Entity}DetailView
      id={resolvedParams.id}
    />
  );
}
```

---

### Step 7: Barrel Export Pattern

Always maintain barrel exports so consumers can import cleanly:

1. **In `/src/feature/{feature-name}/view/index.ts`**:
   ```ts
   export * from "./{Entity}View";
   export * from "./{Entity}DetailView";
   ```

2. **In `/src/feature/{feature-name}/index.ts`**:
   ```ts
   export * from "./models";
   export * from "./schema";
   export * from "./constants";
   export * from "./services";
   export * from "./actions";
   export * from "./hooks";
   export * from "./components";
   export * from "./container";
   export * from "./view";
   ```

3. **In page route (`src/app/**/page.tsx`)**:
   ```ts
   import { {Entity}View } from "@/feature/{feature-name}";
   ```

---

### Step 8: Styling & Layout Guidelines

- **Tailwind CSS v4**: Prioritize Tailwind utility classes (e.g., `flex`, `grid`, `gap-4`, `w-full`).
- **Dynamic Classes**: Always use `cn(...)` from `@/lib/utils` when applying the `className` prop.
- **Responsiveness**: Use standard breakpoints (`sm:`, `md:`, `lg:`, `xl:`, `2xl:`) to handle responsive layouts (e.g., stacked on mobile, side-by-side on `xl:`).
- **Dark Mode**: Use project dark theme semantic classes (e.g. `dark:bg-bg-primary`, `dark:border-border-secondary`).
- **Figma Tracing**: When aligning with Figma designs, optionally retain metadata attributes:
  ```tsx
  data-node-id="1186:32255"
  data-name="Guru Kelas View"
  ```

---

### Step 9: Common Mistakes to Avoid

- **Placing Business Logic in View**: Do not write heavy queries, mutation triggers, or form handlers inside `view/`. Views are layout and container orchestrators.
- **Incorrect File Naming**: Avoid names like `{Entity}PageView.tsx` or `{Entity}Screen.tsx`. Always use `{Entity}View.tsx`.
- **Not Awaiting Params in Next.js 15 `page.tsx`**: In Next.js 15, `params` and `searchParams` are Promises. Always `await params` in `page.tsx` before passing down to the View.
- **Missing Barrel Exports**: Forgetting to add `export * from "./{Entity}View"` in `view/index.ts` or missing `export * from "./view"` in the feature `index.ts`.
- **Hardcoding Dimensions**: Avoid rigid fixed widths on outer view elements; use `w-full`, `max-w-*`, `mx-auto`, and responsive breakpoints.
- **Omitting `className` prop**: Always support `className?: string` in `{ViewName}Props` to allow wrapper flexibility.

---

### Step 10: Reference Implementations

When creating or modifying views, refer to these established production implementations:
- **Standard Container Delegation**: `src/feature/guru/kelas/view/GuruKelasView.tsx`
- **Parameterized Detail View**: `src/feature/guru/kelas/view/GuruKelasDetailView.tsx`
- **Multi-Container Dashboard View**: `src/feature/guru/dashboard/view/GuruDashboardView.tsx` & `src/feature/siswa/lms/view/LmsDashboardView.tsx`
- **Suspense-Wrapped View**: `src/feature/siswa/ujian/view/UjianView.tsx`
- **Standalone Layout View**: `src/feature/auth/view/LoginView.tsx`
