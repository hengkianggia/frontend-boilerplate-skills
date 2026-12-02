# AI Assistant Instructions: Creating Components in `/src/feature/*/components`

## Purpose

This instruction guides AI assistants on how to create feature-specific components in the `/src/feature/*/components` directory according to the project's established patterns and conventions.

## Context

The `/src/feature/*/components` directory contains feature-specific UI components that are used within a particular feature. These components should be reusable within the feature and follow consistent patterns with the rest of the application.

## Component Creation Process

### Step 1: Assess Component Suitability

Before creating a component in `/src/feature/*/components`, verify that it:

- Is specific to the current feature but may be reused within that feature
- Has functionality tied to the feature's business logic
- Will be used multiple times within the feature
- Doesn't belong in the global `/src/components/common` directory

### Step 2: Check for Existing Components

- Search the `/src/feature/*/components` directory for similar components
- Look in `/src/components/ui` and `/src/components/form` for existing implementations
- Consider extending or modifying existing components instead of creating new ones
- Check if the component already exists in the same feature

### Step 3: Determine Component Type

Components should be categorized as:

- Form components (dialogs, forms, inputs)
- Display components (lists, tables, cards)
- Interactive components (buttons, modals, dropdowns)
- Container components (wrappers, layouts specific to the feature)

### Step 4: Component Implementation Requirements

#### 4.1 File Structure

- Use PascalCase for component file names: `UserForm.tsx`, `UserList.tsx`, `DialogAddUser.tsx`
- Export the component as default export when it's the main export
- Use named exports for helper components or related functions
- Include proper TypeScript typing

#### 4.2 Component Template

```tsx
// File: /src/feature/{feature-name}/components/{ComponentName}.tsx
'use client'

 
import { cn } from '@/lib/utils'
// Import other necessary components from global or UI libraries
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
// Import feature-specific dependencies
import { IRes{Entity} } from '../models/{featureName}Model'
import use{Entity}Form from '../hooks/use{Entity}Form'

// Define TypeScript interface for props
interface {ComponentName}Props {
  data?: IRes{Entity}
  isEditMode?: boolean
  onSuccess?: () => void
  className?: string
  // Add other specific props here
}

// Component implementation
const {ComponentName} = ({
  data,
  isEditMode = false,
  onSuccess,
  className,
  ...props
}: {ComponentName}Props) => {
  return (
    <div className={cn('base-classes', className)} {...props}>
      {/* Component content */}
    </div>
  )
}

{ComponentName}.displayName = '{ComponentName}'

export default {ComponentName}
```

#### 4.3 TypeScript Best Practices

- Use descriptive type annotations for parameters and return values
- Leverage existing types from the project when possible
- Use generics when appropriate for flexibility
- Define clear return types using TypeScript interfaces or types
- Use optional parameters with `?` when appropriate

### Step 5: Naming Conventions

- Use PascalCase for component names: `UserForm`, `DialogAddUser`, `UserList`
- Use descriptive names that clearly indicate the component's purpose
- Follow consistent naming patterns with existing components
- Include the entity name in the component name when appropriate: `{Entity}Form`, `{Entity}List`, `DialogAdd{Entity}`

### Step 6: Documentation Standards

- Add JSDoc comments for all components
- Describe parameters and return values
- Include examples when beneficial
- Document any side effects or special behaviors
- Mention dependencies that the component relies on

### Step 7: Styling Guidelines

- Prioritize Tailwind CSS v4 utility classes
- Use the `cn` utility from `@/lib/utils` for combining classes
- Leverage the custom theme in `globals.css` using `@theme`
- Use consistent color palette and spacing tokens
- Implement dark mode variants with `dark:` prefix
- No `tailwind.config.js` - configuration is in CSS via `@theme`

### Step 8: Component Patterns to Follow

#### 8.1 Form Component Pattern

```tsx
// File: /src/feature/{feature-name}/components/{Entity}Form.tsx
'use client'

import { Button } from '@/components/ui/button'
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from '@/components/ui/dialog'
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from '@/components/ui/form'
import { Input } from '@/components/ui/input'
import { IRes{Entity} } from '../models/{featureName}Model'
import use{Entity}Form from '../hooks/use{Entity}Form'

interface {Entity}FormProps {
  data?: IRes{Entity}
  isEditMode?: boolean
}

const {Entity}Form = ({ data, isEditMode = false }: {Entity}FormProps) => {
  const {
    openModal,
    setOpenModal,
    form,
    onSubmit,
    isPending
  } = use{Entity}Form({ isEditMode, data })

  return (
    <Dialog open={openModal} onOpenChange={setOpenModal}>
      <DialogTrigger asChild>
        <Button variant="default">
          {isEditMode ? 'Edit {Entity}' : 'Add New {Entity}'}
        </Button>
      </DialogTrigger>
      <DialogContent className="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>
            {isEditMode ? 'Edit {Entity}' : 'Add New {Entity}'}
          </DialogTitle>
          <DialogDescription>
            {isEditMode
              ? 'Make changes to the {entity}.'
              : 'Fill in the form to create a new {entity}.'
            }
          </DialogDescription>
        </DialogHeader>
        <Form {...form}>
          <form onSubmit={onSubmit} className="space-y-4">
            <FormField
              control={form.control}
              name="name"
              render={({ field }) => (
                <FormItem>
                  <FormLabel>Name</FormLabel>
                  <FormControl>
                    <Input placeholder="Enter name" {...field} />
                  </FormControl>
                  <FormMessage />
                </FormItem>
              )}
            />
            {/* Add more fields as needed */}

            <DialogFooter>
              <Button type="submit" disabled={isPending}>
                {isPending ? 'Saving...' : 'Save Changes'}
              </Button>
            </DialogFooter>
          </form>
        </Form>
      </DialogContent>
    </Dialog>
  )
}

export default {Entity}Form
```

#### 8.2 List Component Pattern

```tsx
// File: /src/feature/{feature-name}/components/{Entity}List.tsx
'use client'

import { ColumnDef } from '@tanstack/react-table'
import LoadingGlobal from '@/components/loading/LoadingGlobal'
import { GlobalTable } from '@/components/common/GlobalTable'
import { useGet{Entity}List } from '../actions/useGet{Entity}List'
import { IRes{Entity} } from '../models/{featureName}Model'
import {Entity}Form from './{Entity}Form'

const {Entity}List = () => {
  const { data, isSuccess, isLoading, isError } = useGet{Entity}List()
  const meta = data?.meta

  const columns: ColumnDef<IRes{Entity}>[] = [
    {
      accessorKey: 'name',
      header: 'Name',
    },
    {
      accessorKey: 'createdAt',
      header: 'Created At',
      cell: ({ row }) => {
        const date = new Date(row.original.createdAt)
        return date.toLocaleDateString()
      },
    },
    {
      id: 'actions',
      header: 'Actions',
      cell: ({ row }) => (
        <div className="flex space-x-2">
          <{Entity}Form data={row.original} isEditMode={true} />
          {/* Add delete button or other actions */}
        </div>
      ),
    },
  ]

  if (isLoading) return <LoadingGlobal />
  if (isError) return <div>Error loading data</div>

  return (
    <div>
      <GlobalTable
        columns={columns}
        data={data?.data || []}
        meta={meta}
      />
    </div>
  )
}

export default {Entity}List
```

#### 8.3 Delete Component Pattern

```tsx
// File: /src/feature/{feature-name}/components/Delete{Entity}Button.tsx
import { Button } from '@/components/ui/button'
import useDelete{Entity} from '../hooks/useDelete{Entity}'

const Delete{Entity}Button = ({
  id,
  onSuccess,
}: {
  id: string
  onSuccess?: () => void
}) => {
  const { handleDelete, isPending } = useDelete{Entity}({
    id,
    onSuccess,
  })

  return (
    <Button
      type="button"
      variant={'destructive'}
      onClick={handleDelete}
      disabled={isPending}
    >
      {isPending ? 'Deleting...' : 'Delete'}
    </Button>
  )
}

export default Delete{Entity}Button
```

### Step 9: Common Component Categories

#### 9.1 Form Components

- Dialog forms: `DialogAdd{Entity}`, `DialogEdit{Entity}`
- Input forms: `{Entity}Form`, `{Entity}Input`
- Validation forms: `{Entity}ValidationForm`

#### 9.2 Display Components

- Lists: `{Entity}List`, `{Entity}Table`
- Cards: `{Entity}Card`, `{Entity}Preview`
- Details: `{Entity}Detail`, `{Entity}Summary`

#### 9.3 Interactive Components

- Buttons: `Delete{Entity}Button`, `Edit{Entity}Button`
- Modals: `Modal{Entity}`, `Confirm{Entity}Modal`
- Dropdowns: `{Entity}Dropdown`, `{Entity}Menu`

### Step 10: Performance Considerations

- Use React.memo for components that render frequently with the same props
- Implement proper callback memoization with useCallback when needed
- Consider code splitting for heavy components
- Use virtualization for large lists

### Step 11: Testing Considerations

- Write unit tests for complex components using React Testing Library
- Test different prop combinations
- Verify accessibility features
- Test user interactions and state changes

### Step 12: Quality Assurance

- Verify the component follows the established patterns
- Check that TypeScript interfaces are properly defined
- Ensure all parameters are properly typed
- Confirm the component has a clear, single responsibility
- Test that the component handles edge cases appropriately

### Step 13: Integration

After creating the component:

- Import it in other components using: `import {ComponentName} from '@/feature/{feature-name}/components/{ComponentName}'`
- Update documentation if necessary
- Consider adding JSDoc for better IDE support

## Common Mistakes to Avoid

- Creating components that are too specific to one use case
- Not using TypeScript for type safety
- Creating components with multiple responsibilities
- Not handling edge cases properly
- Creating components that modify global state unexpectedly
- Not following consistent naming conventions
- Not leveraging existing UI components from the design system

## Reference Implementation

When implementing, always refer to existing components in `/src/feature/faq/components` for pattern consistency, particularly the `DialogAddNewFaqCategory.tsx`, `ListFaqCategory.tsx`, and `DialogDeleteFaqCategory.tsx` files which serve as reference implementations.
