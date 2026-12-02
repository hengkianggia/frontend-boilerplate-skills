# AI Assistant Instructions: Creating Zustand Stores in `/src/store`

## Purpose
This instruction guides AI assistants on how to create global state stores using Zustand in the `/src/store` directory according to the project's established patterns and conventions.

## Context
The `/src/store` directory contains global state management stores using Zustand. These stores manage application-wide state that needs to be accessed across multiple components and features.

## Store Creation Process

### Step 1: Assess Store Suitability
Before creating a store in `/src/store`, verify that the state:
- Needs to be accessed across multiple components/features
- Represents global application state (not component-local state)
- Would benefit from centralized management
- Doesn't belong in a feature-specific context

### Step 2: Check for Existing Stores
- Search the `/src/store` directory for similar stores
- Look for existing patterns and reuse where appropriate
- Consider extending existing stores instead of creating new ones

### Step 3: Create the Store File
Create a single file in `/src/store` with the naming convention: `{storeName}Store.ts`

### Step 4: Store Implementation Requirements

#### 4.1 File: `{storeName}Store.ts`
- Import `create` from 'zustand'
- Define a TypeScript interface for the store state
- Use the `create()` function with proper typing
- Follow the callback pattern with `set` parameter
- Export the store hook with proper naming

Template:
```ts
import { create } from 'zustand'

// Define the state interface
interface {StoreName}State {
  // State properties
  property: Type
  // Action methods
  setProperty: (value: Type) => void
  reset: () => void
}

// Create and export the store
export const use{StoreName}Store = create<{StoreName}State>()((set) => ({
  // Initial state values
  property: initialValue,
  
  // Action implementations
  setProperty: (value) => set({ property: value }),
  reset: () => set({ property: initialValue }),
}))
```

#### 4.2 State Interface
- Define all state properties and action methods
- Use descriptive and consistent naming
- Include proper TypeScript types for all properties
- Group related properties logically

#### 4.3 Store Creation
- Use the generic type parameter: `create<{StoreName}State>()`
- Use the callback function pattern: `(set) => ({ ... })`
- Use the `set()` function for state updates

### Step 5: Action Method Patterns

#### 5.1 Simple State Updates
```ts
setProperty: (value) => set({ property: value })
```

#### 5.2 State Updates Based on Current State
```ts
increment: () => set((state) => ({ count: state.count + 1 }))
```

#### 5.3 Multiple Property Updates
```ts
reset: () => set({ property1: initialValue1, property2: initialValue2 })
```

#### 5.4 Using `get` for Complex Logic
```ts
toggle: () => set((state) => ({ isActive: !state.isActive })),
updateBasedOnCurrent: () => set((state, get) => {
  const currentState = get()
  return { property: currentState.otherProperty * 2 }
})
```

### Step 6: TypeScript Best Practices
- Define clear interfaces for state structures
- Use union types for properties that can have multiple values
- Leverage existing types from the project when possible
- Use nullable types appropriately (e.g., `User | null`)

### Step 7: State Initialization Guidelines
- Initialize primitive values with appropriate defaults
- Initialize objects with `null` or empty objects as appropriate
- Initialize arrays as empty arrays: `[]`
- Initialize booleans with `false` unless there's a specific reason to default to `true`

### Step 8: Async Operations Pattern
For stores that handle async operations:
```ts
fetchData: async () => {
  set({ loading: true, error: null })
  try {
    const response = await fetch('/api/data')
    const data = await response.json()
    set({ data, loading: false })
  } catch (error) {
    set({ error: 'Failed to fetch data', loading: false })
  }
}
```

### Step 9: Persistence Pattern (When Needed)
If state persistence is required:
```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

// Use persist middleware
export const useStore = create(
  persist(
    (set) => ({
      // store implementation
    }),
    {
      name: 'unique-storage-key',
    }
  )
)
```

### Step 10: Store Patterns to Follow

#### 10.1 Basic Counter Store
```ts
import { create } from 'zustand'

interface CounterState {
  count: number
  increment: () => void
  decrement: () => void
  reset: () => void
}

export const useCounterStore = create<CounterState>()((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}))
```

#### 10.2 User State Store
```ts
import { create } from 'zustand'

interface UserState {
  user: User | null
  isLoading: boolean
  setUser: (user: User) => void
  setLoading: (loading: boolean) => void
  logout: () => void
}

export const useUserStore = create<UserState>()((set) => ({
  user: null,
  isLoading: false,
  setUser: (user) => set({ user }),
  setLoading: (isLoading) => set({ isLoading }),
  logout: () => set({ user: null }),
}))
```

### Step 11: Component Usage Pattern
When using stores in components:
```tsx
'use client'

import { use{StoreName}Store } from '@/store/{storeName}Store'

const MyComponent = () => {
  const { property, setProperty } = use{StoreName}Store()
  
  return (
    <div>
      {/* Use store state and actions */}
    </div>
  )
}
```

### Step 12: Quality Assurance
- Verify the store follows the established patterns
- Check that TypeScript interfaces are properly defined
- Ensure all actions properly update state
- Confirm the store hook name follows the `use{StoreName}Store` pattern
- Test that the store initializes with correct default values

### Step 13: Integration
After creating the store:
- Import it in components using: `import { useStoreName } from '@/store/storeNameStore'`
- Update documentation if necessary
- Consider adding tests for complex stores

## Common Mistakes to Avoid
- Creating stores for component-local state (use React useState instead)
- Not using TypeScript interfaces for state definition
- Improper state updates (not using `set()` function)
- Incorrect naming conventions for store hooks
- Forgetting to properly type action parameters
- Not initializing state with appropriate default values
- Overcomplicating stores with too many unrelated responsibilities

## Reference Implementation
When implementing, always refer to existing stores in `/src/store` for pattern consistency, particularly the `authStore.ts` which serves as a reference implementation.