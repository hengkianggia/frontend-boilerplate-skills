# AI Assistant Instructions: Creating Global Hooks in `/src/hooks`

## Purpose

This instruction guides AI assistants on how to create reusable global hooks in the `/src/hooks` directory according to the project's established patterns and conventions.

## Context

The `/src/hooks` directory contains global custom React hooks that are used across multiple features and sections of the application. These hooks should encapsulate reusable logic, follow React best practices, and maintain consistent patterns.

## Hook Creation Process

### Step 1: Assess Hook Suitability

Before creating a hook in `/src/hooks`, verify that it:

- Encapsulates logic that is used across multiple components/features
- Follows the single responsibility principle
- Will be reused multiple times throughout the application
- Doesn't belong in a feature-specific directory
- Abstracts away complex logic or state management patterns

### Step 2: Check for Existing Hooks

- Search the `/src/hooks` directory for similar hooks
- Look for existing patterns and reuse where appropriate
- Consider extending or modifying existing hooks instead of creating new ones
- Check if the functionality already exists in external libraries

### Step 3: Determine File Location

Hooks should be organized in appropriate files within `/src/hooks`:

- Single hook: `useHookName.ts`
- Related hooks: `useHookName.ts`, `useAnotherHook.ts`
- Multiple related hooks: `useCollection.ts` (for a set of related hooks)

### Step 4: Hook Implementation Requirements

#### 4.1 File Structure

- Use camelCase with 'use' prefix for hook file names: `useModal.ts`, `useDebounce.ts`, `useLocalStorage.ts`
- Export the hook as default export when it's the main export
- Use named exports for helper functions or related hooks
- Include proper TypeScript typing

#### 4.2 Hook Implementation Template

```ts
'use client'

import { useState, useEffect, useCallback, useRef } from 'react'

/**
 * Brief description of what the hook does
 * @param param1 Description of the first parameter
 * @param param2 Description of the second parameter
 * @returns Description of the return value
 */
export const useHookName = (param1?: Type, param2?: Type) => {
  // State declarations
  const [state, setState] = useState<Type>(initialValue)

  // Ref declarations (if needed)
  const ref = useRef<Type>()

  // Memoized values (if needed)
  const memoizedValue = useMemo(() => {
    // computation
    return computedValue
  }, [dependencies])

  // Callback functions
  const callbackFunction = useCallback(() => {
    // implementation
  }, [dependencies])

  // Effects
  useEffect(() => {
    // effect implementation
    return () => {
      // cleanup if needed
    }
  }, [dependencies])

  // Return value - typically an object with state and functions
  return {
    state,
    setState,
    callbackFunction,
    memoizedValue,
  }
}
```

#### 4.3 TypeScript Best Practices

- Use descriptive type annotations for parameters and return values
- Leverage existing types from the project when possible
- Use generics when appropriate for flexibility
- Define clear return types using TypeScript interfaces or types
- Use optional parameters with `?` when appropriate

### Step 5: Naming Conventions

- Always prefix custom hooks with `use`: `useModal`, `useDebounce`, `useLocalStorage`
- Use descriptive names that clearly indicate the hook's purpose
- Follow consistent naming patterns with existing hooks
- Use camelCase for hook names: `useClickOutside`, `useKeyPress`, `usePrevious`

### Step 6: Documentation Standards

- Add JSDoc comments for all hooks
- Describe parameters and return values
- Include examples when beneficial
- Document any side effects or special behaviors
- Mention dependencies that the hook relies on

### Step 7: React Best Practices

- Follow the Rules of Hooks (only call hooks at the top level)
- Always include dependencies in useCallback, useMemo, and useEffect
- Clean up subscriptions, timers, and event listeners in effects
- Use appropriate React hooks (useState, useEffect, useCallback, useMemo, useRef, etc.)

### Step 8: Hook Patterns to Follow

#### 8.1 State Management Hook

```ts
'use client'

import { useState, useCallback } from 'react'

interface UseToggleReturn {
  value: boolean
  toggle: () => void
  setTrue: () => void
  setFalse: () => void
}

/**
 * A hook for managing boolean state with toggle functionality
 * @param initialState Initial state value (defaults to false)
 * @returns Object containing the current value and toggle functions
 */
export const useToggle = (initialState: boolean = false): UseToggleReturn => {
  const [value, setValue] = useState<boolean>(initialState)

  const toggle = useCallback(() => setValue((v) => !v), [])
  const setTrue = useCallback(() => setValue(true), [])
  const setFalse = useCallback(() => setValue(false), [])

  return { value, toggle, setTrue, setFalse }
}
```

#### 8.2 Effect-Based Hook

```ts
'use client'

import { useState, useEffect } from 'react'

/**
 * A hook that tracks window dimensions
 * @returns Object containing current window width and height
 */
export const useWindowSize = () => {
  const [windowSize, setWindowSize] = useState({
    width: 0,
    height: 0,
  })

  useEffect(() => {
    // Handler for window resize
    const handleResize = () => {
      setWindowSize({
        width: window.innerWidth,
        height: window.innerHeight,
      })
    }

    // Set initial size
    handleResize()

    // Add event listener
    window.addEventListener('resize', handleResize)

    // Cleanup function
    return () => window.removeEventListener('resize', handleResize)
  }, [])

  return windowSize
}
```

#### 8.3 Event Listener Hook

```ts
'use client'

import { useEffect, useRef } from 'react'

/**
 * A hook that executes a callback when clicking outside a specified element
 * @param ref Reference to the element to detect outside clicks for
 * @param callback Function to execute when clicking outside
 */
export const useClickOutside = <T extends HTMLElement>(
  ref: React.RefObject<T>,
  callback: () => void
) => {
  const callbackRef = useRef(callback)
  callbackRef.current = callback

  useEffect(() => {
    const handleClickOutside = (event: MouseEvent) => {
      if (ref.current && !ref.current.contains(event.target as Node)) {
        callbackRef.current()
      }
    }

    document.addEventListener('mousedown', handleClickOutside)
    return () => {
      document.removeEventListener('mousedown', handleClickOutside)
    }
  }, [ref])
}
```

#### 8.4 Debounce Hook

```ts
'use client'

import { useState, useEffect } from 'react'

/**
 * A hook that debounces a value
 * @param value The value to debounce
 * @param delay The delay in milliseconds
 * @returns The debounced value
 */
export const useDebounce = <T>(value: T, delay: number): T => {
  const [debouncedValue, setDebouncedValue] = useState<T>(value)

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value)
    }, delay)

    return () => {
      clearTimeout(timer)
    }
  }, [value, delay])

  return debouncedValue
}
```

### Step 9: Common Hook Categories

#### 9.1 State Management Hooks

- Toggle switches: `useToggle`, `useBoolean`
- Form state: `useForm`, `useInput`
- Local storage: `useLocalStorage`, `useSessionStorage`

#### 9.2 Event Handling Hooks

- Click outside: `useClickOutside`
- Key press: `useKeyPress`, `useKeyCombo`
- Scroll: `useScrollPosition`, `useScrollDirection`

#### 9.3 Lifecycle Hooks

- Mount status: `useIsMounted`
- Previous value: `usePrevious`
- Window size: `useWindowSize`

#### 9.4 Data Handling Hooks

- Debouncing: `useDebounce`
- Throttling: `useThrottle`
- Async state: `useAsync`, `useApi`

### Step 10: Performance Considerations

- Use useCallback to prevent unnecessary re-renders of child components
- Use useMemo for expensive calculations
- Clean up resources in useEffect cleanup functions
- Avoid creating new objects/functions in render phase unnecessarily

### Step 11: Testing Considerations

- Write unit tests for complex hooks using React Hooks Testing Library
- Test different parameter combinations
- Verify cleanup functions work properly
- Test edge cases and error conditions

### Step 12: Quality Assurance

- Verify the hook follows the established patterns
- Check that TypeScript interfaces are properly defined
- Ensure all dependencies are properly included in hooks
- Confirm the hook has a clear, single responsibility
- Test that the hook handles edge cases appropriately

### Step 13: Integration

After creating the hook:

- Import it in components using: `import { useHookName } from '@/hooks/useHookName'`
- Update documentation if necessary
- Consider adding JSDoc for better IDE support

## Common Mistakes to Avoid

- Creating hooks that are too specific to one component
- Not using TypeScript for type safety
- Forgetting to include dependencies in useCallback, useMemo, or useEffect
- Not cleaning up subscriptions, timers, or event listeners
- Calling hooks conditionally or in loops
- Not following the 'use' prefix naming convention
- Creating hooks that modify global state in unexpected ways

## Reference Implementation

When implementing, always refer to existing hooks in `/src/hooks` for pattern consistency, particularly the `useModal.ts`, `useGoBack.ts`, and `useDebounce.ts` files which serve as reference implementations.
