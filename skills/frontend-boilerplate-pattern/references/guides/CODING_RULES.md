# Project Coding Rules & Guidelines

This document outlines the coding standards, patterns, and best practices for the CMS Super Apps project. AI tools and developers should follow these rules to ensure consistency and maintainability.

## 1. Architecture & Project Structure

### 1.1 Feature-Based Architecture

- Organize code using feature-based architecture in the `/src/feature` directory
- Each feature should have subdirectories: `actions`, `components`, `constants`, `hooks`, `models`, `schema`, `services`, `view`
- Some features may also have a `container` directory for container components
- Follow the pattern: `feature-name/actions`, `feature-name/components`, `feature-name/constants`, etc.
- **Table Column Definitions**: Place TanStack Table `ColumnDef` hooks in `/src/feature/{feature-name}/constants/{entity}Columns.tsx` (e.g. `testColumns.tsx`, `subjectColumns.tsx`). Re-export from `List.tsx` for backward compatibility.
- **Button & Dialog Styling**: All create/submit buttons use `bg-brand-500 hover:bg-brand-600 text-white shadow-md transition-all`. All modal dialog headers use `bg-brand-500 p-6 text-white`.
- **API Base URL & Endpoints**: `NEXT_PUBLIC_API_BASE_URL` includes the API version (e.g. `http://localhost:8080/api/v1/`). Service files must omitting `/api/v1` prefix from endpoint strings (e.g. `/admin/tests` instead of `/api/v1/admin/tests`). Next.js Proxy route automatically handles mapping.

### 1.2 Component Organization

- Place reusable UI components in `/src/components`
- Place feature-specific components in `/src/feature/{feature-name}/components`
- Use atomic design principles where appropriate
- Container components can be placed in `/src/feature/{feature-name}/container` when needed
- View components are placed in `/src/feature/{feature-name}/view` and act as the top-level screen representation connecting Next.js App Router (`src/app/**/page.tsx`) to feature containers/components

### 1.3 State Management

- Use Zustand for global state management (stored in `/src/store`)
- Use React hooks for local component state
- Use `nuqs` for URL-based state management (search params, filters)
- Follow the pattern: `use{FeatureName}Store` for store definitions

### 1.4 Technology Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **State Management**: Zustand (Global), React Query (Server), Nuqs (URL)
- **Forms**: React Hook Form + Zod
- **UI Components**: Radix UI + Shadcn/ui patterns
- **Date Handling**: Native Date or libraries as needed
- **Icons**: Lucide React

## 2. Naming Conventions

### 2.1 Files and Directories

- Use PascalCase for React components: `UserProfile.tsx`, `LoginForm.tsx`
- Use camelCase for utility files: `utils.ts`, `apiHelpers.ts`
- Use kebab-case for directory names: `user-profile`, `auth-services`
- Directory names should be plural for collections: `components`, `models`, `services`

### 2.2 Variables and Functions

- Use camelCase for variables and functions: `getUserData`, `isLoading`
- Use PascalCase for React components and TypeScript interfaces: `UserCard`, `IUserData`
- Use UPPERCASE for constants: `API_ENDPOINTS`, `MAX_FILE_SIZE`

### 2.3 Hooks

- Prefix custom hooks with `use`: `useAuth`, `useApiCall`
- Name hooks descriptively: `useLogin`, `useUserData`, `useFormValidation`
- Global hooks are stored in `/src/hooks`

## 3. TypeScript Best Practices

### 3.1 Type Definitions

- Define TypeScript interfaces in the `/src/feature/{feature-name}/models` directory
- Use descriptive interface names: `IUser`, `ILoginBody`, `IUserProfile`
- Prefer interfaces over types for object definitions
- Use consistent naming: `I{Entity}{Action}` for request/response types

### 3.2 Type Safety

- Always define prop types for React components
- Use strict typing for function parameters and return values
- Leverage TypeScript generics when appropriate
- Use zod for runtime validation with `z.infer<typeof schema>`

## 4. Component Development

### 4.1 React Components

- Use functional components with TypeScript
- Follow the pattern: `'use client'` directive for client components
- Use React.FC type annotation when needed: `const MyComponent: React.FC<Props> = ({}) => {}`
- Use Radix UI primitives and shadcn/ui components where appropriate

### 4.2 Component Structure

- Organize component code in this order:
  1. Imports
  2. Type definitions
  3. Component declaration
  4. Main JSX return
  5. Export statement

### 4.3 Props Handling

- Destructure props in the function signature
- Use default values when appropriate
- Validate required props with TypeScript

## 5. API Integration & Data Fetching

### 5.1 API Service Layer

- Create API service files in `/src/feature/{feature-name}/services`
- Use axios instance from `/src/lib/axios.ts`
- Follow the pattern: `{featureName}Service.ts`
- Services should return promises that resolve to data directly

### 5.2 React Query Integration

- Use React Query for server state management
- Create custom hooks in `/src/feature/{feature-name}/actions` or `/src/feature/{feature-name}/hooks`
- Use descriptive query/mutation keys: `['users', 'profile']`, `['posts', 'create']`
- Configure default options in `/src/providers/ReactQueryProviders.tsx`

### 5.3 Error Handling

- Implement proper error handling in API calls
- Use try/catch blocks where appropriate
- Display user-friendly error messages with toast notifications
- Handle authentication errors with automatic logout

## 6. Forms & Validation

### 6.1 Form Handling

- Use react-hook-form for form management
- Use Zod for form validation schemas
- Store validation schemas in `/src/feature/{feature-name}/schema`
- Use shadcn/ui form components for consistent styling

### 6.2 Form Components

- Create reusable form components in `/src/components/form`
- Use consistent styling and validation patterns
- Follow accessibility best practices
- Integrate with toast notifications for user feedback

## 7. Data Display & Tables

### 7.1 Tanstack Table

- Use `@tanstack/react-table` for complex data tables
- Use the reusable `GlobalTable` component (`/src/components/common/GlobalTable`) for consistent table UI
- Implement server-side pagination, sorting, and filtering
- Handle loading and empty states gracefully

## 7. Styling & UI

### 7.1 Tailwind CSS (v4)

- Use Tailwind CSS v4 utility classes for styling
- Leverage the custom theme defined in `globals.css` using the new `@theme` directive
- Use consistent spacing and color tokens
- Use Tailwind's dark mode variants with `dark:` prefix
- No `tailwind.config.js` - configuration is in CSS via `@theme`

### 7.2 CCSS Custom Properties & Utilities

- Use CSS custom properties defined in `globals.css` for consistent theming
- Use semantic variable names: `--color-brand-500`, `--spacing-lg`
- Define custom utilities in `globals.css` with `@utility` directive (Tailwind v4 syntax)

### 7.3 Responsive Design

- Implement responsive design using Tailwind's responsive prefixes
- Follow the breakpoints defined in `globals.css`
- Use responsive modifiers: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`

## 8. Authentication & Authorization

### 8.1 Authentication Flow

- Use the auth store (`/src/store/authStore.ts`) for authentication state
- Implement middleware for protected routes in `/src/middleware.ts`
- Use `jose` library for JWT decoding and verification (lightweight alternative to jsonwebtoken)
- Follow the session management pattern in `/src/lib/session.ts`
- Use CSRF token protection for state-changing requests

### 8.2 Protected Routes

- Use middleware for route protection
- Implement proper redirect logic for authenticated/unauthenticated users
- Hydrate authentication state with `AuthHydrator` component

## 9. Testing

### 9.1 Unit Tests

- Write unit tests for utility functions and pure functions
- Use Jest for testing JavaScript/TypeScript logic

### 9.2 Component Tests

- Write component tests using React Testing Library
- Test user interactions and state changes

## 10. Performance Optimization

### 10.1 Code Splitting

- Use dynamic imports for code splitting when appropriate
- Implement lazy loading for non-critical components
- Use Next.js built-in optimization features

### 10.2 Memoization

- Use React.memo for component memoization when needed
- Use useMemo and useCallback hooks appropriately
- Leverage React Query caching for server state

## 11. Accessibility

### 11.1 ARIA Attributes

- Use appropriate ARIA attributes for accessibility
- Follow WCAG guidelines
- Use Radix UI primitives which provide accessibility out of the box

### 11.2 Semantic HTML

- Use semantic HTML elements where appropriate
- Maintain proper heading hierarchy
- Ensure proper labeling of form elements

## 12. Security

### 12.1 Input Validation

- Validate all user inputs on both client and server
- Sanitize user-generated content
- Use Zod for runtime validation

### 12.2 CSRF Protection

- Implement CSRF token protection as shown in axios configuration
- Automatically attach CSRF tokens to mutating requests when authenticated
- Handle CSRF token refresh automatically

## 13. Internationalization (i18n)

### 13.1 Language Support

- Currently using hardcoded text with Indonesian/English mixed
- Plan for centralized translation management when implementing i18n

## 14. Documentation

### 14.1 Code Comments

- Add meaningful comments for complex logic
- Document public APIs and exported functions
- Use JSDoc for function documentation

### 14.2 README Updates

- Update README files when adding major features
- Document API endpoints and usage examples

## 15. Git Workflow

### 15.1 Commit Messages

- Follow conventional commits format
- Use imperative mood: "Add feature" not "Added feature" or "Adds feature"

### 15.2 Branching Strategy

- Use feature branches for new development
- Follow the naming convention: `feature/{feature-name}`, `fix/{issue-description}`

## 16. Environment Configuration

### 16.1 Environment Variables

- Use NEXT*PUBLIC*\* prefix for client-side environment variables
- Store sensitive data securely on the server-side
- Document required environment variables in README

## 17. Folder Structure Convention

```
src/
├── app/                 # Next.js app router pages
│   ├── (admin)/         # Admin section pages
│   ├── (full-width-pages)/ # Full width pages (auth, error)
│   └── api/             # API routes
├── components/          # Reusable UI components
│   ├── common/          # Global common components (e.g. GlobalTable)
│   ├── ui/              # UI primitives (buttons, inputs, etc.)
│   └── ...              # Other component categories
├── feature/             # Feature-based modules
│   └── {feature-name}/
│       ├── actions/     # React Query mutations/queries (hooks)
│       ├── components/  # Feature-specific components
│       ├── container/   # Container components (when needed)
│       ├── hooks/       # Custom hooks logic
│       ├── models/      # TypeScript interfaces/types
│       ├── schema/      # Validation schemas (zod)
│       ├── services/    # API service functions
│       └── view/        # View components (page content)
├── hooks/               # Global custom hooks
├── lib/                 # Utility functions and libraries (axios, utils)
├── store/               # Global state stores (Zustand)
└── ...                  # Other root directories
```

## 18. Common Patterns to Follow

### 18.1 Data Fetching Pattern

```typescript
// In services directory
const featureService = {
  getData: (params) =>
    axiosInstance.get(`/endpoint`, params).then((res) => res.data),
  postData: (data) =>
    axiosInstance.post(`/endpoint`, data).then((res) => res.data),
}

// In actions/hooks directory
const useGetData = () => {
  return useQuery({
    queryKey: ['feature', 'data'],
    queryFn: () => featureService.getData(),
  })
}
```

### 18.2 Form Validation Pattern

```typescript
// In schema directory
const formSchema = z.object({
  field: z.string().min(1, 'Field is required'),
})

// In component
const form = useForm<z.infer<typeof formSchema>>({
  resolver: zodResolver(formSchema),
})
```

### 18.3 Store Pattern

```typescript
// In store directory
interface State {
  data: DataType | null
  setData: (data: DataType) => void
}

export const useStore = create<State>()((set) => ({
  data: null,
  setData: (data) => set({ data }),
}))
```

### 18.4 API Service Pattern

```typescript
// In services directory
import axiosInstance from '@/lib/axios'

const entityService = {
  getAll: () => axiosInstance.get('/entities').then((res) => res.data),
  getById: (id: string) =>
    axiosInstance.get(`/entities/${id}`).then((res) => res.data),
  create: (data: CreateDto) =>
    axiosInstance.post('/entities', data).then((res) => res.data),
  update: (id: string, data: UpdateDto) =>
    axiosInstance.put(`/entities/${id}`, data).then((res) => res.data),
  delete: (id: string) =>
    axiosInstance.delete(`/entities/${id}`).then((res) => res.data),
}

export default entityService
```

## 19. Code Formatting & Linting

### 19.1 Prettier Configuration

- Use single quotes for strings
- No semicolons
- Trailing commas enabled
- Print width of 80 characters
- Tab width of 2 spaces
- Use arrow parens consistently

### 19.2 ESLint Configuration

- Extends Next.js core web vitals
- Follow recommended TypeScript practices
- Enforce consistent code style

Following these rules will ensure consistency, maintainability, and optimal performance across the project.
