# AI Assistant Instructions: Creating Actions in `/src/feature/*/actions`

## Purpose

This instruction guides AI assistants on how to create React Query hooks in the `/src/feature/*/actions` directory according to the project's established patterns and conventions.

## Context

The `/src/feature/*/actions` directory contains React Query hooks for data fetching and mutations. These hooks abstract API calls and provide a clean interface for components to interact with data.

## Action Creation Process

### Step 1: Assess Action Suitability

Before creating an action in `/src/feature/*/actions`, verify that it:

- Represents a data fetching or mutation operation
- Uses React Query for server state management
- Follows the established patterns for query and mutation keys
- Interacts with the corresponding service in the same feature

### Step 2: Check for Existing Actions

- Search the `/src/feature/*/actions` directory for similar actions
- Look for existing patterns and reuse where appropriate
- Consider extending or modifying existing actions instead of creating new ones
- Check if the functionality already exists in external libraries

### Step 3: Determine Action Type

Actions should be categorized as:

- Queries (useQuery) for data fetching
- Mutations (useMutation) for data creation, updates, or deletions
- Combined hooks that use both queries and mutations

### Step 4: Action Implementation Requirements

#### 4.1 File Structure

- Use camelCase with descriptive names: `useGetUser.ts`, `useCreatePost.ts`, `useDeleteItem.ts`
- Export the hook as default export when it's the main export
- Use named exports for helper functions or related hooks
- Include proper TypeScript typing

#### 4.2 Query Action Template

```ts
// File: /src/feature/{feature-name}/actions/useGet{Entity}.ts
import { useQuery } from '@tanstack/react-query'
import { useSearchParams } from 'next/navigation'
import { GlobalParams } from '@/models/globalResponseModel'
import {featureName}Service from '../services/{featureName}Service'

export function useGet{Entity}({ size }: { size?: number } = {}) {
  const searchParams = useSearchParams()
  const query = useQuery({
    queryKey: ['get-{entity}', searchParams.toString()],
    queryFn: () => {
      const params: GlobalParams = {
        page: Number(searchParams.get('page')) || 1,
        size: size || Number(searchParams.get('size')) || 10,
        sort: searchParams.get('sort') || '',
        search: searchParams.get('search') || '',
      }
      return {featureName}Service.getList(params)
    },
  })

  return query
}

/**
 * Note: For complex URL state management (search, filters, pagination),
 * consider using `nuqs` (Next.js URL Query Strings) to manage searchParams
 * type-safely and efficiently, instead of raw `useSearchParams`.
 */
```

#### 4.3 Mutation Action Template

```ts
// File: /src/feature/{feature-name}/actions/useCreate{Entity}.ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import {featureName}Service from '../services/{featureName}Service'
import { useGet{Entity} } from './useGet{Entity}'

const useCreate{Entity} = () => {
  const queryClient = useQueryClient()
  const { refetch } = useGet{Entity}()

  return useMutation({
    mutationKey: ['create-{entity}'],
    mutationFn: (data: ICreate{Entity}Body) => {featureName}Service.create(data),
    onSuccess: (data) => {
      refetch()
      console.log('Create {entity} success:', data)
    },
    onError: (error: any) => {
      console.error('Create {entity} failed:', error)
    },
  })
}

export default useCreate{Entity}
```

#### 4.4 Detail Query Action Template

```ts
// File: /src/feature/{feature-name}/actions/useGet{Entity}Detail.ts
import { useQuery } from '@tanstack/react-query'
import {featureName}Service from '../services/{featureName}Service'

const useGet{Entity}Detail = ({ id }: { id: string }) => {
  const query = useQuery({
    queryKey: ['get-detail-{entity}', id],
    queryFn: () => {featureName}Service.getById({ id }),
  })

  return query
}

export default useGet{Entity}Detail
```

#### 4.5 Delete Mutation Action Template

```ts
// File: /src/feature/{feature-name}/actions/useDelete{Entity}.ts
import { useMutation } from '@tanstack/react-query'
import {featureName}Service from '../services/{featureName}Service'
import { useGet{Entity} } from './useGet{Entity}'

const useDelete{Entity} = ({ id }: { id: string }) => {
  const { refetch } = useGet{Entity}()

  const mutation = useMutation({
    mutationKey: ['delete-{entity}', id],
    mutationFn: () => {featureName}Service.delete({ id }),
    onSuccess: (data) => {
      refetch()
      console.log('Delete {entity} success:', data)
    },
    onError: (error: any) => {
      console.error('Delete {entity} failed:', error)
    },
  })

  return mutation
}

export default useDelete{Entity}
```

#### 4.6 TypeScript Best Practices

- Use descriptive type annotations for parameters and return values
- Leverage existing types from the project when possible
- Use generics when appropriate for flexibility
- Define clear return types using TypeScript interfaces or types
- Use optional parameters with `?` when appropriate

### Step 5: Naming Conventions

- Use camelCase with 'use' prefix: `useGetUser`, `useCreatePost`, `useDeleteItem`
- Use descriptive names that clearly indicate the action's purpose
- Follow consistent naming patterns with existing actions
- Include HTTP verb in the name when appropriate: `useGet`, `useCreate`, `useUpdate`, `useDelete`

### Step 6: Documentation Standards

- Add JSDoc comments for all actions
- Describe parameters and return values
- Include examples when beneficial
- Document any side effects or special behaviors
- Mention dependencies that the action relies on

### Step 7: React Query Best Practices

- Use descriptive query/mutation keys: `['get-users']`, `['create-user']`, `['update-user', userId]`
- Include entity IDs in keys when appropriate: `['get-user', userId]`
- Use proper cache invalidation with `refetch()` or `invalidateQueries()`
- Handle loading and error states appropriately

### Step 8: Action Patterns to Follow

#### 8.1 List Query Pattern

```ts
import { useQuery } from '@tanstack/react-query'
import { useSearchParams } from 'next/navigation'
import { GlobalParams } from '@/models/globalResponseModel'
import {featureName}Service from '../services/{featureName}Service'

export function useGet{Entity}List({ size }: { size?: number } = {}) {
  const searchParams = useSearchParams()
  const query = useQuery({
    queryKey: ['get-{entity}-list', searchParams.toString()],
    queryFn: () => {
      const params: GlobalParams = {
        page: Number(searchParams.get('page')) || 1,
        size: size || Number(searchParams.get('size')) || 10,
        sort: searchParams.get('sort') || '',
        search: searchParams.get('search') || '',
      }
      return {featureName}Service.getList(params)
    },
  })

  return query
}
```

#### 8.2 Create Mutation Pattern

```ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import {featureName}Service from '../services/{featureName}Service'
import { useGet{Entity}List } from './useGet{Entity}List'

const useCreate{Entity} = () => {
  const queryClient = useQueryClient()
  const { refetch } = useGet{Entity}List()

  return useMutation({
    mutationKey: ['create-{entity}'],
    mutationFn: (data: ICreate{Entity}Body) => {featureName}Service.create(data),
    onSuccess: (data) => {
      refetch()
      console.log('Create {entity} success:', data)
    },
    onError: (error: any) => {
      console.error('Create {entity} failed:', error)
    },
  })
}

export default useCreate{Entity}
```

#### 8.3 Update Mutation Pattern

```ts
import { useMutation } from '@tanstack/react-query'
import {featureName}Service from '../services/{featureName}Service'
import { useGet{Entity}List } from './useGet{Entity}List'

const useUpdate{Entity} = ({ id }: { id: string }) => {
  const { refetch } = useGet{Entity}List()

  return useMutation({
    mutationKey: ['update-{entity}', id],
    mutationFn: (data: IUpdate{Entity}Body) => {featureName}Service.update({ id, body: data }),
    onSuccess: (data) => {
      refetch()
      console.log('Update {entity} success:', data)
    },
    onError: (error: any) => {
      console.error('Update {entity} failed:', error)
    },
  })
}

export default useUpdate{Entity}
```

### Step 9: Common Action Categories

#### 9.1 Query Actions

- List queries: `useGet{Entity}List`, `useGetAll{Entity}`
- Detail queries: `useGet{Entity}Detail`, `useGet{Entity}ById`
- Search queries: `useSearch{Entity}`, `useFilter{Entity}`

#### 9.2 Mutation Actions

- Create mutations: `useCreate{Entity}`, `useAdd{Entity}`
- Update mutations: `useUpdate{Entity}`, `useEdit{Entity}`
- Delete mutations: `useDelete{Entity}`, `useRemove{Entity}`

### Step 10: Performance Considerations

- Use proper query keys to avoid unnecessary refetches
- Implement proper cache invalidation strategies
- Consider using `staleTime` and `gcTime` options appropriately
- Use optimistic updates when appropriate for better UX

### Step 11: Testing Considerations

- Write unit tests for complex actions using React Query Testing Library
- Test different parameter combinations
- Verify cache invalidation works properly
- Test error handling and loading states

### Step 12: Quality Assurance

- Verify the action follows the established patterns
- Check that TypeScript interfaces are properly defined
- Ensure all dependencies are properly included in hooks
- Confirm the action has a clear, single responsibility
- Test that the action handles edge cases appropriately

### Step 13: Integration

After creating the action:

- Import it in components using: `import use{ActionName} from '@/feature/{feature-name}/actions/use{ActionName}'`
- Update documentation if necessary
- Consider adding JSDoc for better IDE support

## Common Mistakes to Avoid

- Creating actions that are too specific to one component
- Not using TypeScript for type safety
- Forgetting to include proper query/mutation keys
- Not properly invalidating cache after mutations
- Not handling loading/error states properly
- Not following the 'use' prefix naming convention
- Creating actions that bypass React Query's caching mechanisms

## Reference Implementation

When implementing, always refer to existing actions in `/src/feature/faq/actions` for pattern consistency, particularly the `useCreateFaqItem.ts`, `useGetListFaqItem.ts`, and `useDeleteFaqItem.ts` files which serve as reference implementations.
