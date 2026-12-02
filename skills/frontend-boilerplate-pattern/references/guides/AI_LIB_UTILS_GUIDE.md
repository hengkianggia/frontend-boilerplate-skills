# AI Assistant Instructions: Creating Global Utils in `/src/lib`

## Purpose
This instruction guides AI assistants on how to create reusable utility functions in the `/src/lib` directory according to the project's established patterns and conventions.

## Context
The `/src/lib` directory contains global utility functions and libraries that are used across multiple features and sections of the application. These utilities should be generic, well-tested, and follow consistent patterns.

## Utility Creation Process

### Step 1: Assess Utility Suitability
Before creating a utility in `/src/lib`, verify that it:
- Is used across multiple features/components
- Performs generic operations (not tied to specific business logic)
- Will be reused multiple times throughout the application
- Doesn't belong in a feature-specific directory
- Provides a clear, single responsibility function

### Step 2: Check for Existing Utilities
- Search the `/src/lib` directory for similar utilities
- Look for existing patterns and reuse where appropriate
- Consider extending or modifying existing utilities instead of creating new ones
- Check if the functionality already exists in external libraries

### Step 3: Determine File Location
Utilities should be organized in appropriate files within `/src/lib`:
- Common utilities: `utils.ts`
- Specific category utilities: `stringUtils.ts`, `arrayUtils.ts`, etc.
- Large utility sets: create dedicated files like `validation.ts`, `helpers.ts`

### Step 4: Utility Implementation Requirements

#### 4.1 File Structure
- Use camelCase for utility file names: `utils.ts`, `stringUtils.ts`, `validation.ts`
- Group related utilities in the same file
- Export utilities individually for tree-shaking
- Use clear, descriptive function names

#### 4.2 Function Implementation Template
```ts
/**
 * Brief description of what the function does
 * @param param1 Description of the first parameter
 * @param param2 Description of the second parameter
 * @returns Description of the return value
 */
export const functionName = (param1: Type, param2?: Type): ReturnType => {
  // Implementation
  return result
}

/**
 * Alternative arrow function syntax for complex functions
 */
export const complexFunction = (param1: Type, param2: Type): ReturnType => {
  // Implementation with proper error handling
  if (someCondition) {
    throw new Error('Descriptive error message')
  }
  
  return result
}
```

#### 4.3 TypeScript Best Practices
- Use descriptive type annotations
- Leverage existing types from the project when possible
- Use generics when appropriate for flexibility
- Define clear return types
- Use optional parameters with `?` when appropriate

### Step 5: Naming Conventions
- Use camelCase for function names: `formatDate`, `validateEmail`, `calculateTotal`
- Use descriptive names that clearly indicate the function's purpose
- Follow consistent naming patterns with existing utilities
- Use prefixes for related functions: `isAuthenticated`, `isEmailValid`, `isArrayEmpty`

### Step 6: Documentation Standards
- Add JSDoc comments for all utility functions
- Describe parameters and return values
- Include examples when beneficial
- Document any side effects or special behaviors

### Step 7: Error Handling
- Handle edge cases gracefully
- Throw descriptive errors when appropriate
- Return appropriate default values for invalid inputs
- Consider returning Result types for complex operations

### Step 8: Utility Patterns to Follow

#### 8.1 Simple Transformation Utility
```ts
/**
 * Formats a date string to the specified format
 * @param date The date to format
 * @param format The format string (defaults to 'YYYY-MM-DD')
 * @returns The formatted date string
 */
export const formatDate = (date: Date | string, format: string = 'YYYY-MM-DD'): string => {
  const dateObj = typeof date === 'string' ? new Date(date) : date
  
  if (isNaN(dateObj.getTime())) {
    throw new Error('Invalid date provided to formatDate')
  }
  
  // Format implementation
  const year = dateObj.getFullYear()
  const month = String(dateObj.getMonth() + 1).padStart(2, '0')
  const day = String(dateObj.getDate()).padStart(2, '0')
  
  return format
    .replace('YYYY', String(year))
    .replace('MM', month)
    .replace('DD', day)
}
```

#### 8.2 Validation Utility
```ts
/**
 * Validates if the provided string is a valid email address
 * @param email The email string to validate
 * @returns True if the email is valid, false otherwise
 */
export const isValidEmail = (email: string): boolean => {
  if (!email || typeof email !== 'string') {
    return false
  }
  
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return emailRegex.test(email)
}
```

#### 8.3 Array/Object Utility
```ts
/**
 * Removes duplicate items from an array based on a key function
 * @param array The array to deduplicate
 * @param keyFn Function to extract the key for comparison
 * @returns A new array with duplicates removed
 */
export const uniqBy = <T>(array: T[], keyFn: (item: T) => any): T[] => {
  const seen = new Set()
  return array.filter(item => {
    const key = keyFn(item)
    if (seen.has(key)) {
      return false
    }
    seen.add(key)
    return true
  })
}
```

#### 8.4 Async Utility
```ts
/**
 * Delays execution for the specified number of milliseconds
 * @param ms Number of milliseconds to delay
 * @returns A promise that resolves after the delay
 */
export const delay = (ms: number): Promise<void> => {
  return new Promise(resolve => setTimeout(resolve, ms))
}
```

### Step 9: Common Utility Categories

#### 9.1 String Utilities
- Formatting functions: `capitalize`, `truncate`, `slugify`
- Validation functions: `isValidEmail`, `isValidPhone`
- Manipulation functions: `removeSpecialChars`, `toCamelCase`

#### 9.2 Array/Object Utilities
- Filtering: `uniqBy`, `groupBy`, `partition`
- Transformation: `mapKeys`, `mapValues`, `flatten`
- Checking: `isEmpty`, `hasProperty`

#### 9.3 Type Utilities
- Type guards: `isString`, `isObject`, `isArray`
- Conversion: `toNumber`, `toString`, `toArray`

#### 9.4 DOM/Browser Utilities
- Element manipulation: `getElementById`, `hasClass`
- Storage: `localStorageGet`, `localStorageSet`
- URL: `getQueryParam`, `buildUrl`

### Step 10: Performance Considerations
- Use memoization for expensive computations
- Avoid unnecessary object/array creation
- Consider using `WeakMap`/`WeakSet` for caching when appropriate
- Optimize for the most common use cases

### Step 11: Testing Considerations
- Write unit tests for complex utility functions
- Test edge cases and error conditions
- Consider property-based testing for transformation functions
- Ensure utilities are pure when possible

### Step 12: Quality Assurance
- Verify the utility follows the established patterns
- Check that TypeScript interfaces are properly defined
- Ensure all parameters are properly typed
- Confirm the function has a clear, single responsibility
- Test that the utility handles edge cases appropriately

### Step 13: Integration
After creating the utility:
- Import it in components using: `import { utilityName } from '@/lib/utils'`
- Update documentation if necessary
- Consider adding JSDoc for better IDE support

## Common Mistakes to Avoid
- Creating utilities that are too specific to one feature
- Not using TypeScript for type safety
- Creating functions with multiple responsibilities
- Not handling edge cases properly
- Creating utilities that modify input parameters instead of returning new values
- Not following consistent naming conventions
- Creating utilities that have side effects when they should be pure functions

## Reference Implementation
When implementing, always refer to existing utilities in `/src/lib/utils.ts` for pattern consistency, particularly the `cn` utility function which serves as a reference implementation.