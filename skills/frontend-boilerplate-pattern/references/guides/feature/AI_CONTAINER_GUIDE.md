# AI Assistant Instructions: Creating Containers in `/src/feature/*/container`

## Purpose
This instruction guides AI assistants on how to create container components in the `/src/feature/*/container` directory according to the project's established patterns and conventions.

## Context
The `/src/feature/*/container` directory contains container components that orchestrate multiple sub-components within a feature. These containers typically combine form components, list components, and other UI elements to create a complete feature section.

## Container Creation Process

### Step 1: Assess Container Suitability
Before creating a container in `/src/feature/*/container`, verify that it:
- Orchestrates multiple related components within a feature
- Groups related functionality together
- Provides a logical separation between presentation and orchestration
- Doesn't belong in the global `/src/components/common` directory

### Step 2: Check for Existing Containers
- Search the `/src/feature/*/container` directory for similar containers
- Look for existing patterns and reuse where appropriate
- Consider extending or modifying existing containers instead of creating new ones
- Check if the functionality already exists in external libraries

### Step 3: Determine Container Type
Containers should be categorized as:
- Entity containers (manage a specific entity like users, posts, etc.)
- Feature containers (group related functionality)
- Layout containers (organize components in a specific layout)

### Step 4: Container Implementation Requirements

#### 4.1 File Structure
- Use PascalCase for container file names: `UserContainer.tsx`, `PostContainer.tsx`, `SettingsContainer.tsx`
- Export the container as default export when it's the main export
- Use named exports for helper components or related functions
- Include proper TypeScript typing

#### 4.2 Container Template
```tsx
// File: /src/feature/{feature-name}/container/{Entity}Container.tsx
import {ComponentName} from '../components/{ComponentName}'
import {Entity}List from '../components/{Entity}List'
// Import other related components

const {Entity}Container = () => {
  return (
    <div className="space-y-4">
      <div className="flex justify-end">
        <{ComponentName} />
      </div>
      <{Entity}List />
    </div>
  )
}

export default {Entity}Container
```

#### 4.3 TypeScript Best Practices
- Use descriptive type annotations for parameters and return values
- Leverage existing types from the project when possible
- Use generics when appropriate for flexibility
- Define clear return types using TypeScript interfaces or types
- Use optional parameters with `?` when appropriate

### Step 5: Naming Conventions
- Use PascalCase for container names: `UserContainer`, `ProductContainer`, `SettingsContainer`
- Use descriptive names that clearly indicate the container's purpose
- Follow consistent naming patterns with existing containers
- Include the entity name in the container name when appropriate: `{Entity}Container`

### Step 6: Documentation Standards
- Add JSDoc comments for all containers
- Describe parameters and return values
- Include examples when beneficial
- Document any side effects or special behaviors
- Mention dependencies that the container relies on

### Step 7: Styling Guidelines
- Prioritize Tailwind CSS v4 utility classes
- Use the `cn` utility from `@/lib/utils` for combining classes
- Leverage the custom theme in `globals.css` using `@theme`
- Use consistent color palette and spacing tokens
- Implement dark mode variants with `dark:` prefix
- No `tailwind.config.js` - configuration is in CSS via `@theme`

### Step 8: Container Patterns to Follow

#### 8.1 Entity Container Pattern
```tsx
// File: /src/feature/{feature-name}/container/{Entity}Container.tsx
import DialogAddNew{Entity} from '../components/DialogAddNew{Entity}'
import {Entity}List from '../components/{Entity}List'
// Import other related components

const {Entity}Container = () => {
  return (
    <div className="space-y-4">
      <div className="flex justify-end">
        <DialogAddNew{Entity} />
      </div>
      <{Entity}List />
    </div>
  )
}

export default {Entity}Container
```

#### 8.2 Feature Container Pattern
```tsx
// File: /src/feature/{feature-name}/container/{Feature}Container.tsx
import {ComponentName} from '../components/{ComponentName}'
import {AnotherComponent} from '../components/{AnotherComponent}'
import {Entity}List from '../components/{Entity}List'

const {Feature}Container = () => {
  return (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="text-xl font-semibold">{Feature} Management</h2>
        <{ComponentName} />
      </div>
      <{Entity}List />
      <{AnotherComponent} />
    </div>
  )
}

export default {Feature}Container
```

#### 8.3 Layout Container Pattern
```tsx
// File: /src/feature/{feature-name}/container/{Layout}Container.tsx
import {ComponentName} from '../components/{ComponentName}'
import {Entity}List from '../components/{Entity}List'

const {Layout}Container = () => {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
      <div className="space-y-4">
        <{ComponentName} />
      </div>
      <div className="space-y-4">
        <{Entity}List />
      </div>
    </div>
  )
}

export default {Layout}Container
```

### Step 9: Common Container Categories

#### 9.1 Entity Containers
- Manage a specific entity: `UserContainer`, `ProductContainer`
- Include form and list components for the entity
- Handle creation, listing, and editing of the entity

#### 9.2 Feature Containers
- Group related functionality: `DashboardContainer`, `SettingsContainer`
- Combine multiple components to create a feature section
- Provide a cohesive user experience for the feature

#### 9.3 Layout Containers
- Organize components in specific layouts: `TwoColumnContainer`, `TabbedContainer`
- Focus on presentation and arrangement of components
- Separate layout concerns from business logic

### Step 10: Performance Considerations
- Use React.memo for containers that render frequently with the same props
- Implement proper callback memoization with useCallback when needed
- Consider code splitting for heavy containers
- Optimize rendering of child components

### Step 11: Testing Considerations
- Write unit tests for complex containers using React Testing Library
- Test different prop combinations
- Verify accessibility features
- Test user interactions and state changes

### Step 12: Quality Assurance
- Verify the container follows the established patterns
- Check that TypeScript interfaces are properly defined
- Ensure all parameters are properly typed
- Confirm the container has a clear, single responsibility
- Test that the container handles edge cases appropriately

### Step 13: Integration
After creating the container:
- Import it in other components using: `import {Entity}Container from '@/feature/{feature-name}/container/{Entity}Container'`
- Update documentation if necessary
- Consider adding JSDoc for better IDE support

## Common Mistakes to Avoid
- Creating containers that are too specific to one use case
- Not using TypeScript for type safety
- Creating containers with multiple responsibilities
- Not handling edge cases properly
- Creating containers that modify global state unexpectedly
- Not following consistent naming conventions
- Not leveraging existing components from the feature

## Reference Implementation
When implementing, always refer to existing containers in `/src/feature/faq/container` for pattern consistency, particularly the `FaqCategoryContainer.tsx` and `FaqItemContainer.tsx` files which serve as reference implementations.