# AI Assistant Instructions: Creating Components in `/src/components/common`

## Purpose

This instruction guides AI assistants on how to create reusable global components in the `/src/components/common` directory according to the project's established patterns and conventions.

## Context

The `/src/components/common` directory contains truly universal UI components that are used across multiple features and sections of the application. These components should be generic, well-tested, and follow consistent patterns.

## Component Creation Process

### Step 1: Assess Component Suitability

Before creating a component in `/src/components/common`, verify that it:

- Is used across multiple features/pages
- Has generic functionality (not tied to specific business logic)
- Will be reused multiple times throughout the application
- Doesn't belong in a feature-specific directory

### Step 2: Check for Existing Components

- Search the `/src/components/common` directory for similar components
- Look in `/src/components/ui` and `/src/components/form` for existing implementations
- Consider extending or modifying existing components instead of creating new ones

### Step 3: Create the Component Directory Structure

Create the following structure for each new component:

```
/src/components/common/{ComponentName}/
├── {ComponentName}.tsx
├── index.ts
└── {ComponentName}.module.css (if needed)
```

### Step 4: Component Implementation Requirements

#### 4.1 File: `{ComponentName}.tsx`

- Include `'use client'` directive at the top
- Use TypeScript interfaces for props
- Follow the component template below:

```tsx
'use client'

 
import { cn } from '@/lib/utils'
// Import other necessary components or utilities

// Define TypeScript interface for props
interface {ComponentName}Props extends React.HTMLAttributes<HTML{ElementType}> {
  children?: React.ReactNode
  className?: string
  // Add other specific props here
}

// Component implementation
const {ComponentName} = React.forwardRef<HTML{ElementType}, {ComponentName}Props>(
  ({ children, className, ...props }, ref) => {
    return (
      <HTMLTag
        ref={ref}
        className={cn(
          '{base-tailwind-classes}',
          className
        )}
        {...props}
      >
        {children}
      </HTMLTag>
    )
  }
)

{ComponentName}.displayName = '{ComponentName}'

export default {ComponentName}
```

#### 4.2 File: `index.ts`

```ts
export { default as {ComponentName} } from './{ComponentName}'
```

#### 4.3 File: `{ComponentName}.module.css` (if needed)

Only create if you need custom CSS beyond Tailwind utilities:

```css
.component-class {
  /* Custom styles that can't be achieved with Tailwind */
}
```

### Step 5: Styling Guidelines

- Prioritize Tailwind CSS utility classes
- Use the `cn` utility from `@/lib/utils` for combining classes
- Leverage the custom theme in `globals.css`
- Use consistent color palette and spacing tokens
- Implement dark mode variants with `dark:` prefix

### Step 6: Accessibility Requirements

- Include proper ARIA attributes where needed
- Ensure keyboard navigability
- Follow semantic HTML practices
- Test with screen readers when possible

### Step 7: TypeScript Best Practices

- Define clear interfaces for props
- Use generic types when appropriate
- Leverage existing types from the project
- Use `React.PropsWithChildren` when the component accepts children

### Step 8: Component Patterns to Follow

#### 8.1 Forward Ref Pattern

```tsx
const Component = React.forwardRef<HTMLDivElement, Props>((props, ref) => {
  // component implementation
})
```

#### 8.2 Class Name Merging

```tsx
className={cn('base-classes', additionalClasses, props.className)}
```

#### 8.3 Spreading Props

```tsx
<Component {...props} additionalProp={value} />
```

### Step 9: Common Component Examples

#### 9.1 Simple Wrapper Component

```tsx
'use client'

 
import { cn } from '@/lib/utils'

interface WrapperProps extends React.HTMLAttributes<HTMLDivElement> {
  children: React.ReactNode
}

const Wrapper = React.forwardRef<HTMLDivElement, WrapperProps>(
  ({ children, className, ...props }, ref) => {
    return (
      <div
        ref={ref}
        className={cn('bg-white p-4 dark:bg-gray-900', className)}
        {...props}
      >
        {children}
      </div>
    )
  }
)

Wrapper.displayName = 'Wrapper'

export default Wrapper
```

#### 9.2 Component with Variants

```tsx
'use client'

 
import { cn } from '@/lib/utils'
import { cva, type VariantProps } from 'class-variance-authority'

const badgeVariants = cva(
  'inline-flex items-center rounded-full px-3 py-1 text-xs font-semibold transition-colors focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/80',
        secondary:
          'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        destructive:
          'bg-destructive text-destructive-foreground hover:bg-destructive/80',
      },
    },
    defaultVariants: {
      variant: 'default',
    },
  }
)

interface BadgeProps
  extends React.HTMLAttributes<HTMLDivElement>,
    VariantProps<typeof badgeVariants> {}

const Badge = React.forwardRef<HTMLDivElement, BadgeProps>(
  ({ className, variant, ...props }, ref) => {
    return (
      <div
        ref={ref}
        className={cn(badgeVariants({ variant }), className)}
        {...props}
      />
    )
  }
)

Badge.displayName = 'Badge'

export default Badge
```

### Step 10: Quality Assurance

- Verify the component renders correctly in different contexts
- Test with different props and edge cases
- Ensure accessibility compliance
- Confirm it follows the design system

### Step 11: Integration

After creating the component:

- Import it in other components using: `import { ComponentName } from '@/components/common/ComponentName'`
- Update documentation if necessary
- Consider adding Storybook stories for visual testing

## Common Mistakes to Avoid

- Creating components that are too specific to one feature
- Not using TypeScript interfaces for props
- Forgetting the `'use client'` directive
- Not properly merging className props with cn utility
- Ignoring accessibility requirements
- Hardcoding values instead of using theme tokens

## Reference Implementation

When implementing, always refer to existing components in `/src/components/common`, `/src/components/ui`, or `/src/components/form` for pattern consistency.
