# AI Assistant Instructions: Creating Hooks in `/src/feature/*/hooks`

## Purpose
This instruction guides AI assistants on how to create custom React hooks in the `/src/feature/*/hooks` directory according to the project's established patterns and conventions.

## Context
The `/src/feature/*/hooks` directory contains custom React hooks that encapsulate reusable logic within a specific feature. These hooks typically handle form state, API interactions, and business logic specific to the feature.

## Hook Creation Process

### Step 1: Assess Hook Suitability
Before creating a hook in `/src/feature/*/hooks`, verify that it:
- Encapsulates reusable logic within the feature
- Handles form state, API interactions, or business logic
- Will be used multiple times within the feature
- Doesn't belong in the global `/src/hooks` directory

### Step 2: Check for Existing Hooks
- Search the `/src/feature/*/hooks` directory for similar hooks
- Look for existing patterns and reuse where appropriate
- Consider extending or modifying existing hooks instead of creating new ones
- Check if the functionality already exists in external libraries

### Step 3: Determine Hook Type
Hooks should be categorized as:
- Form hooks (handle form state and submission)
- Data hooks (handle data fetching and mutations)
- Business logic hooks (encapsulate specific business logic)
- UI state hooks (handle UI-related state)

### Step 4: Hook Implementation Requirements

#### 4.1 File Structure
- Use camelCase with 'use' prefix for hook file names: `useUserForm.ts`, `useDeleteUser.ts`, `useUserData.ts`
- Export the hook as default export when it's the main export
- Use named exports for helper functions or related hooks
- Include proper TypeScript typing

#### 4.2 Hook Template
```ts
// File: /src/feature/{feature-name}/hooks/use{Entity}Form.ts
'use client'

import { zodResolver } from '@hookform/resolvers/zod'
import { useForm } from 'react-hook-form'
import { useEffect, useState } from 'react'
import { toast } from 'sonner'
import { AxiosError } from 'axios'
import { ApiError } from '@/models/globalResponseModel'
import { {entity}Schema, {Entity}FormData } from '../schema/{entity}Schema'
import useCreate{Entity} from '../actions/useCreate{Entity}'
import useEdit{Entity} from '../actions/useEdit{Entity}'
import { IRes{Entity} } from '../models/{featureName}Model'

interface Use{Entity}FormProps {
  isEditMode?: boolean
  data?: IRes{Entity}
  onSuccess?: () => void
}

const use{Entity}Form = ({
  isEditMode = false,
  data,
  onSuccess
}: Use{Entity}FormProps = {}) => {
  const [openModal, setOpenModal] = useState(false)
  
  const { mutateAsync: createMutate, isPending: isCreatePending } = useCreate{Entity}()
  const { mutateAsync: editMutate, isPending: isEditPending } = useEdit{Entity}({ id: data?.id || '' })

  const form = useForm<{Entity}FormData>({
    resolver: zodResolver({entity}Schema),
    defaultValues: {
      name: isEditMode && data ? data.name : '',
      // Add other default values
    },
    mode: 'onChange', // Enable form validation on change
  })

  useEffect(() => {
    if (isEditMode && data) {
      form.reset({
        name: data.name || '',
        // Reset other fields
      })
    } else if (!isEditMode) {
      form.reset({
        name: '',
        // Reset other fields to empty
      })
    }
  }, [isEditMode, data, form])

  const onSubmit = async (formData: {Entity}FormData) => {
    try {
      if (isEditMode && data) {
        await editMutate({ body: formData })
        toast.success('Successfully updated!')
      } else {
        await createMutate({ body: formData })
        toast.success('Successfully created!')
      }
      
      setOpenModal(false)
      form.reset()
      onSuccess?.()
    } catch (error: any) {
      toast.error(error.message || 'An error occurred')
    }
  }

  return {
    openModal,
    setOpenModal,
    form,
    onSubmit: form.handleSubmit(onSubmit),
    isPending: isCreatePending || isEditPending,
  }
}

export default use{Entity}Form
```

#### 4.3 TypeScript Best Practices
- Use descriptive type annotations for parameters and return values
- Leverage existing types from the project when possible
- Use generics when appropriate for flexibility
- Define clear return types using TypeScript interfaces or types
- Use optional parameters with `?` when appropriate

### Step 5: Naming Conventions
- Use camelCase with 'use' prefix: `useUserForm`, `useDeleteUser`, `useUserData`
- Use descriptive names that clearly indicate the hook's purpose
- Follow consistent naming patterns with existing hooks
- Include the entity name in the hook name when appropriate: `use{Entity}Form`, `use{Entity}Data`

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

#### 8.1 Form Hook Pattern
```ts
// File: /src/feature/{feature-name}/hooks/use{Entity}Form.ts
'use client'

import { zodResolver } from '@hookform/resolvers/zod'
import { useForm } from 'react-hook-form'
import { useEffect, useState } from 'react'
import { toast } from 'sonner'
import { AxiosError } from 'axios'
import { ApiError } from '@/models/globalResponseModel'
import { {entity}Schema, {Entity}FormData } from '../schema/{entity}Schema'
import useCreate{Entity} from '../actions/useCreate{Entity}'
import useEdit{Entity} from '../actions/useEdit{Entity}'
import { IRes{Entity} } from '../models/{featureName}Model'

interface Use{Entity}FormProps {
  isEditMode?: boolean
  data?: IRes{Entity}
  onSuccess?: () => void
}

const use{Entity}Form = ({
  isEditMode = false,
  data,
  onSuccess
}: Use{Entity}FormProps = {}) => {
  const [openModal, setOpenModal] = useState(false)
  
  const { mutateAsync: createMutate, isPending: isCreatePending } = useCreate{Entity}()
  const { mutateAsync: editMutate, isPending: isEditPending } = useEdit{Entity}({ id: data?.id || '' })

  const isPending = isEditMode ? isEditPending : isCreatePending

  const form = useForm<{Entity}FormData>({
    resolver: zodResolver({entity}Schema),
    defaultValues: {
      name: isEditMode && data ? data.name : '',
      // Add other default values
    },
    mode: 'onChange', // Enable form validation on change
  })

  const handleSubmit = async (value: {Entity}FormData) => {
    const body = {
      name: value.name,
      // Add other properties
    }

    const mutationPromise = isEditMode
      ? editMutate({ body })
      : createMutate({ body })

    toast.promise(mutationPromise, {
      loading: isEditMode ? 'Updating...' : 'Adding...',
      success: () => {
        setOpenModal(false)
        form.reset()
        onSuccess?.()
        return isEditMode ? 'Successfully updated!' : 'Successfully added!'
      },
      error: (err: AxiosError) => {
        const error: ApiError = err.response?.data as ApiError
        return error?.message ?? (isEditMode ? 'Failed to update!' : 'Failed to add!')
      },
    })
  }

  // Check if form is filled
  const isFormFilled = form.watch('name') !== ''

  // Check if form has changed (for edit mode)
  const hasFormChanged = () => {
    if (!isEditMode || !data) return false
    const formData = form.getValues()
    return formData.name !== data.name
  }

  useEffect(() => {
    if (isEditMode && data) {
      form.setValue('name', data.name)
      // Set other values
    }
  }, [isEditMode, data, form])

  return {
    openModal,
    setOpenModal,
    form,
    handleSubmit,
    isPending,
    isFormFilled,
    hasFormChanged,
  }
}

export default use{Entity}Form
```

#### 8.2 Delete Hook Pattern
```ts
// File: /src/feature/{feature-name}/hooks/useDelete{Entity}.ts
'use client'

import { toast } from 'sonner'
import { AxiosError } from 'axios'
import { ApiError } from '@/models/globalResponseModel'
import useDelete{Entity}Action from '../actions/useDelete{Entity}'

const useDelete{Entity} = ({
  id,
  onSuccess,
}: {
  id: string
  onSuccess?: () => void
}) => {
  const { mutateAsync: deleteMutate, isPending } = useDelete{Entity}Action({
    id,
  })

  const handleDelete = async () => {
    toast.promise(deleteMutate(), {
      loading: 'Deleting...',
      success: () => {
        onSuccess?.()
        return 'Successfully deleted!'
      },
      error: (err: AxiosError) => {
        const error: ApiError = err.response?.data as ApiError
        return error?.message ?? 'Failed to delete!'
      },
    })
  }

  return {
    handleDelete,
    isPending,
  }
}

export default useDelete{Entity}
```

#### 8.3 Data Hook Pattern
```ts
// File: /src/feature/{feature-name}/hooks/use{Entity}Data.ts
import { useState, useEffect } from 'react'
import { useGet{Entity}List } from '../actions/useGet{Entity}List'
import { IRes{Entity} } from '../models/{featureName}Model'

const use{Entity}Data = () => {
  const [filteredData, setFilteredData] = useState<IRes{Entity}[]>([])
  const { data, isLoading, isError } = useGet{Entity}List()

  useEffect(() => {
    if (data?.data) {
      // Apply any filtering or processing logic
      setFilteredData(data.data)
    }
  }, [data])

  return {
    data: filteredData,
    isLoading,
    isError,
    refetch: () => {}, // Add refetch function if needed
  }
}

export default use{Entity}Data
```

#### 8.4 URL State Hook Pattern (using Nuqs)
```ts
// File: /src/feature/{feature-name}/hooks/use{Entity}Params.ts
'use client'

import { useQueryState, parseAsInteger, parseAsString } from 'nuqs'

export const use{Entity}Params = () => {
  const [page, setPage] = useQueryState('page', parseAsInteger.withDefault(1))
  const [size, setSize] = useQueryState('size', parseAsInteger.withDefault(10))
  const [search, setSearch] = useQueryState('search', parseAsString.withDefault(''))
  const [sort, setSort] = useQueryState('sort', parseAsString.withDefault(''))

  return {
    page,
    setPage,
    size,
    setSize,
    search,
    setSearch,
    sort,
    setSort,
  }
}
```

### Step 9: Common Hook Categories

#### 9.1 Form Hooks
- Handle form state and submission: `use{Entity}Form`, `use{Entity}Validation`
- Manage form lifecycle: `use{Entity}FormState`
- Handle form-specific business logic: `use{Entity}FormLogic`

#### 9.2 Data Hooks
- Handle data fetching: `use{Entity}Data`, `use{Entity}List`
- Handle data mutations: `use{Entity}Create`, `use{Entity}Update`
- Handle data transformations: `use{Entity}ProcessedData`

#### 9.3 Business Logic Hooks
- Encapsulate specific business logic: `use{Entity}BusinessLogic`
- Handle complex state management: `use{Entity}State`
- Handle side effects: `use{Entity}Effects`

#### 9.4 UI State Hooks
- Handle modal state: `useModalState`, `useDialogState`
- Handle loading states: `useLoadingState`
- Handle UI interactions: `useUIInteractions`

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
- Import it in components using: `import use{HookName} from '@/feature/{feature-name}/hooks/use{HookName}'`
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
When implementing, always refer to existing hooks in `/src/feature/faq/hooks` for pattern consistency, particularly the `useFaqCategoryForm.ts`, `useFaqItemForm.ts`, and `useDeleteFaqCategory.ts` files which serve as reference implementations.